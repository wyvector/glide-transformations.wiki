Welcome to the glide-transformations wiki!
关于圆角或者圆形，有以下描述：
in glide 4.0, RoundedCornersTransformation need implement method updateDiskCacheKey #73

Thanks to the author's library.
This problem can be solved like this:
We can copy RoundedCornersTransformation all code move to your package.
Than override updateDiskCacheKey method like this:
@override
public void updateDiskCacheKey(MessageDigest messageDigest) {
//do nothing
}
and copy the original code into the new transform method.
It's work for me.





圆角：
RequestOptions options = new RequestOptions();
options.centerCrop().transform(new RoundedCorners(round));
Glide.with(context).load(url).apply(options).into(imageView);

你可以用glide 自带的实现圆角