To use this code, follow these instructions:  
1 Create a copy of the latest version of the JavaScript file corresponding to the type of 3ds you want to support.  
`copy "http://githu...sole-connect/latest/new3ds.js" "...\My Document...\myrepo\new3ds.js"`  
Please do not clone!  
2 Create a webpage file (`.html`, `.htm`, `.ht3` etc.)  
3 Inside the html file, put the following text:  
<pre><code>&lt;html&gt;  
    &lt;head&gt;
        &lt;script src="new3ds.js"&gt;&lt;/script&gt;
    &lt;/head&gt;
    &lt;body onload="chooseanid.focus();"&gt;
        &lt;a id="chooseanid" href="#enter"&gt;
        &lt;/a&gt;
    &lt;/body&gt;
&lt;/html&gt;
</code></pre>  
4 Now feel free to customise all you like! However, you might want to look inside the html file corresponding to the type of 3ds you want to support for details on the setup.  
5 The buttons are event driven. The events have the following syntax:  
