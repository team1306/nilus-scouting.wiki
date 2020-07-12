# Saving Scout Reports: Start to Finish
## The Very Beginning
Our saving journey starts- like the user- on the home page, currently `~/season2020/home`. In the context of saving scout reports, we are interested in one specific aspect of the table containing the match schedule- the generated search parameters. Each link in that table is specific to that match and team: it is how the scout report knows what team and match data is being collected for without having to ask. Each link MUST include this information. Links look like: 

`season2020/path_to_scout_page?teamNumber=MYTEAMNUMBER&matchNumber=MYMATCHNUMBER` 

For example, the link for Match 1 team 1306 would look like: 

`season2020/scout?teamNumber=1306&matchNumber=1`

As long as those links are formatted properly, that's all we need to ensure on the home page.
## The Second Stage- Entering information
We are now on the scouting page, and we have to do two things right off the bat: First, we have to read the match and team numbers from the URL insert them into various locations on the page. Then, we have to check if we already have a report for this particular match and team. If so, we need to load it so it can be edited.

It's fairly simple to read URL query parameters with javascript. To make it even simpler, we have a generic script to include in any page that needs to do so: `/static/season2020/js/query-parameters.js`. Right now, everything we need is included in that script, but don't go including it directly- it's possible we might need to link a few other resources with it, so the best thing to do would be to `{% include %}` the html snippet designed to group all of it's resources, called `/templates/season2020/partials/include_queryparameterscripts.html`. The documentation for query parameters is written pretty extensively in that file, so head over there if you want to more about that specifically.

Now that we can load our query parameters, we have to do stuff with them. In the script specific for our scouting page, we ask for the match and team number parameters, throw an error to the user if we don't get them, and put them into the page. **This is an important step**. There are two hidden elements in the scout form that the user never sees- they are for storing the match and team numbers to pass forward when the form is submitted. We insert the correct values into them using the script and then leave them alone. Removing these elements will mean that we don't know what form is for what match!

The second task we do right off the bat is check for a previous submission and fill out the page. To do this we load our storage library, `/static/season2020/js/storageWrapper.js`. Just like query parameters though, don't link it directly; `{% include %}` the partial `include_storagescripts.html` to make sure all of the dependencies and resources come along for the ride. Also like query parameters, the documentation for this specific library is pretty well written inside of its file. 

Once we have the library loaded, we ask for a match report with this match number and team number. If we get one, we go through it, iterating through each of its keys (which represent elements from the form) and filling in their values on the page. Be carefull, though- right now the only `<input>` elements incorporated in this loop are radio buttons, check boxes, and anything whose `value` property changes rather than changing any flags. If you are going to use another type of button or an exotic input type, make sure you test that it loads properly. 