## Configuration in TrueNas Scale by example

### Image to run
You can run the pre-built docker image from https://hub.docker.com/r/tuky/stripcharts.
![sc 01](https://user-images.githubusercontent.com/2981274/217847096-3e3ac652-a74a-4a89-baa6-a1926eba5b3b.png)

### Environment variables

You need an empty git repo to store the stripped down version. Mine is https://github.com/tuky/my-stripped-charts. Go make yourself your own one and create a token, so you can enter a URL for `STRIP_REPO` that the `stripcharts` image can commit and push to.

Also you need to configure `STRIP_INCUBATOR` and `STRIP_REPO` with `|` separated values. Those are the catalog items that will be copied to your git repo.

![sc 02](https://user-images.githubusercontent.com/2981274/217847111-347d0f45-1bde-4928-b84d-647f719ab066.png)
