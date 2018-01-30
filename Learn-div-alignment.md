Pay attention how divs are aligned in horizontal or vertical order.

On index page, under highlights we have three divs that are aligned horizontally.
They are all placed inside div which has "row" class. (Styles for the "row" class are not in style.css, but in one downloaded with response theme.) 
Also each div has class "item-block" which gives them width custom style - investigate #why-us .item-block in style.css.
<!-- HIGHLIGTHS START -->
	<div id="why-us" class="animate-box">
		<div class="container">
			<div class="row">

On services page, each div is under another div with class "row", which makes them to be aligned vertically.
<!-- SERVICES START -->
	<div id="services" class="animate-box">
		<div class="container">
			<div class="row">
Other styles are pretty much the same.. but they are under different name in style.css - #services .item-block

***

**Question:** What line in style.css makes the icons to be align left from the text on services page (they are aligned on top on index page)?

