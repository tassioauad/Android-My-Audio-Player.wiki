#Android My Audio Player

##Summary
1. How to create a player step by step?
2. Full code of "How to create a player?"
3. Custom player layout

##How to create a player step by step?

On layout XML:

<pre>
&lt;RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools" android:layout_width="match_parent"
    android:layout_height="match_parent" android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    android:paddingBottom="@dimen/activity_vertical_margin" tools:context=".MainActivity"&gt;


    &lt;com.tassioauad.myaudioplayer.view.PlayerViewComponent
        android:id="@+id/player"
        android:layout_height="wrap_content"
        android:layout_width="match_parent"
        android:layout_alignParentBottom="true"
        /&gt;

&lt;/RelativeLayout&gt;
</pre>

Inside the Activity:

<pre>
PlayerViewComponent player = (PlayerViewComponent) findViewById(R.id.player);
</pre>

After that, we can send to the component the audio information using the com.tassioauad.myaudioplayer.AudioEntity. We will instantiate a AudioEntity and set it into our PlayerViewComponent.

Instanciation:
<pre>
AudioEntity audioEntity = new AudioEntity() {
            @Override
            public String getImageUrl() {
                return "http://mediad.publicbroadcasting.net/p/kcur/files/201309/waitwaitnew.jpg";
            }

            @Override
            public String getTitle() {
                return "NPR Wait Wait";
            }

            @Override
            public String getSubTitle() {
                return "podcast episode n";
            }

            @Override
            public String getAudioUrl() {
                return "http://podcastdownload.npr.org/anon.npr-podcasts/podcast/344098539/372126500/npr_372126500.mp3";
            }
        }
</pre>

Setting the object AudioEntity into the AudioPLayerComponent object:

<pre>
List<AudioEntity> audioEntityList = new ArrayList<>();
audioEntityList.add(audioEntity);

player.setAudioEntityList(audioEntityList);
</pre>

And finally, call the show() method of the AudioPlayerComponent:

<pre>
player .show();
</pre>

If everthing is ok, we gonna see something like that on your App:

![](http://s23.postimg.org/7eyhejbq3/player.png)

##Full code of "How to create a player?"

Full xml layout code: (activity_main.xml)

<pre>
&lt;RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools" android:layout_width="match_parent"
    android:layout_height="match_parent" android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    android:paddingBottom="@dimen/activity_vertical_margin" tools:context=".MainActivity"&gt;


    &lt;com.tassioauad.myaudioplayer.view.PlayerViewComponent
        android:id="@+id/player"
        android:layout_height="wrap_content"
        android:layout_width="match_parent"
        android:layout_alignParentBottom="true"
        /&gt;

&lt;/RelativeLayout&gt;
</pre>

The full Activity code:

<pre>
public class MainActivity extends Activity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        PlayerViewComponent player = (PlayerViewComponent) findViewById(R.id.player); 

        AudioEntity audioEntity = new AudioEntity() {
            @Override
            public String getImageUrl() {
                return "http://mediad.publicbroadcasting.net/p/kcur/files/201309/waitwaitnew.jpg";
            }

            @Override
            public String getTitle() {
                return "NPR Wait Wait";
            }

            @Override
            public String getSubTitle() {
                return "podcast episode n";
            }

            @Override
            public String getAudioUrl() {
                return "http://podcastdownload.npr.org/anon.npr-podcasts/podcast/344098539/372126500/npr_372126500.mp3";
            }
        }

        List<AudioEntity> audioEntityList = new ArrayList<>();
        audioEntityList.add(audioEntity);

        player.setAudioEntityList(audioEntityList);

        player.show()
    }
}
</pre>

##Custom player layout

You can create a custom layout for the player. You just have to set some components and its ids exactly like bellow:

<pre>
id         -   View 
audioImage - ImageView.
audioTitle - TextView
audioSubTitle - TextView
progressBar - ProgressBar 
playerButtons - ViewGroup (e.g.LinearLayout)
playerLoading - ViewGroup (e.g.LinearLayout)
btnPlay - ImageButton
btnPrevious - ImageButton
btnNext - ImageButton
</pre>

After created your xml layout file containing these components and its respective ids, you have to inflate it into a View instance and set it to the AudioPlayerComponent object like that:

<pre>
View view = getLayoutInflater().inflate(R.layout.customplayer, null);
player.setCustomView(view);
</pre>
