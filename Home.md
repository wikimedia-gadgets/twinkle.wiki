Welcome to the Twinkle wiki! Here, you will find information for coders working on Twinkle.

### Development notes

* We shouldn't use `$.each` anymore for simple array iteration. There's no need for it - all our target browsers support `Array.prototype.forEach`, which is almost certainly going to be faster - and it avoids having to worry about the `index` parameter. `$.each` is still needed for iterating safely over dictionary objects.  _TTO, 2013-12-17_
* AzaToth has lately been using `mw.Api` in new code. Personally, I prefer to stick with `Morebits.wiki.api` - obviously that means that we are stuck with XML, and with the slightly crazy constructor - but until we can write a light "wrapper" that talks to `Morebits.status`, I think we should stick to our own morebits code.  _TTO, 2013-12-17_

### Testing changes

_siddharthvp 2019-06-02_

Quick ways to test changes include:
* Copy-paste the entire module into the browser console. And then run the module's initialisation function. This will have to done every time you the page is reloaded. 
* Create a user subpage with the module's contents and load it using your common.js or skin.js page. 

The recommended way to test large changes is to set up a local webserver. On Windows, you can use MAMP or XAMPP, or the Live Server extension within VS code editor. On Linux, use apache or the VScode extension. Set the document root of the server to the twinkle git directory. Now add the following to your common.js: (You may have to replace the protocol (80) with whichever one you are using.)

```javascript
mw.loader.load('localhost:80/local.js');
```  

Create the file `local.js` in the twinkle directory, and add it to the `.git/info/exclude` file. This way, every time you want to test a new file, you can just edit your `local.js` locally, rather than editing common.js on the wiki. Content of local.js ought to be along the lines of:

```javascript
$(document).ready(function() {
    setTimeout(function() {    // wait for Twinkle to load, to avoid ugly Twinkle undefined or Morebits undefined errors.
        mw.loader.load('localhost:80/morebits.js');   // if your changes includes changes to morebits
        mw.loader.getScript('localhost:80/modules/twinklewarn.js').then(function() {
            Twinkle.warn();  // Module initialisation function, see below for details
        });
    }, 500);
});
```

Every time you make changes to your files locally, the updated script will be loaded in the browser on the next reload. At times, you may have to clear the browser cache to ensure that the latest version of the file on disk is being loaded. 

Module initialisation function: Most modules in Twinkle are initialised by a function like `Twinkle.tag();` or `Twinkle.xfd();` etc, which will re-add menu option in the TW dropdown. For fluff you have to use `Twinkle.init.fluff();`

You may also copy-paste the contents of the initialisation function and tweak it as necessary. This will be useful for situations like:

* You want to test changes in userspace but the module doesn't normally work in this namespace. 
* You are testing changes to admin-only modules but you're not an admin.