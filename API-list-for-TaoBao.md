public abstract int Init(string sdkAppID, string openID);

# class UploadProduct
int UploadProductInfo(string jsonString)

# class DownloadProduct
string DownloadProduct(string jsonString)

# class MainScreen
void LoadingEnvironment (Object fbx)

void VideoPlayer(url mp4)

void Play3DVideo(VideoClip mp4)

# class VoiceInteraction

string SpeechToText(Audio audio)

string GetAction(string text)

void OperateProduct(GameObject gameObject);