Welcome to the Stream-Video-Objective-C wiki!

Note: This project is written in Objective-C.

To stream a video from an URL use following instructions:

First, Import AVKit to your ViewController

#import <AVKit/AVKit.h>

Then, use the following code snippet:

-(void) playVideoFromURL: (NSString *) urlString {
    
    NSURL *url = [NSURL URLWithString:urlString];
    
    AVPlayer *avPlayer = [AVPlayer playerWithURL:url];
    AVPlayerViewController *avPlayerVC = [AVPlayerViewController new];
    avPlayerVC.player = avPlayer;
    
    dispatch_async(dispatch_get_main_queue(), ^{
        [self presentViewController:avPlayerVC animated:YES completion:nil];
    });
}
