Welcome to the BW2 wiki!

## The Ethos

The aim of The Buddha's Words web site ([https://thebuddhaswords.net](https://thebuddhaswords.net)) is to provide free access to the teachings of the Buddha in English and Pali in a format that is easy to navigate and free of any copyright other than any conditions requested by the translators. It is understood that there will be monastics and lay people with low end mobile phones or tablets. This work attempts to address this issue by keeping the size of the entire web site reasonably small and by turning the site into a Progressive Web App (PWA) which will work on a wide range of devices. The team is committed to providing archives of the fully functioning web site that can run from a USB drive connected to a PC or installed onto Android and other devices.  

## Backups 

Tom keep backups locally in a couple of different places and on Google drive as well. New backups are made every time changes are made and Tom has backups going back to the first days of the website development. These backups are the rudimentary version control and, unless a more complex task is undertaken in the future, it seems that we probably don't need branches on Github, especially since there's just a maximum of three of us working on the site going forward. All the "action" will be happening in the js folder and that will be backed up whenever there's a change. The site is designed to work offline so no need to set up a local server etc. 

## Iti

The way the DPD handles the 'iti end quote is to break down the Pali word and end quote and to make a hyperlink of the untranslated Pali word. The user then clicks on the hyperlink to display any matches.

The previous version of the Pali Lookup script managed to break down the word and the end quote but was inconsistent about it. I've included a copy of the code in one of the issues on github. 

## Search Pages

The Pages to search English and to search Pali were created using an application called Searchmaker Pro (See: https://searchmakerpro.com/). It searches a site and generates an index. English has one index and Pali has another. Prior to creating the search indexes the pages are stripped of everything but the text. Paragraphs are retained. During the process of creating the search indexes, Searchmaker Pro requires a template which will become the search page and another (can be the same) page which will become the page displaying the search results.

### Instructions for using Searchmaker Pro to create the search indexes

For English & Pali, remove ALL files from ../home except the two templates and index.htm

For English and Pali, remove directories fonts, js, css, favicon, guide, images

Step 1 Index whole site
Step 2 Point to
Step 3 number of pages to index
do not index these pages: both templates

`Step 4 Window/Frame options
Search results appear: Same window 
result is clicked: Open in new window

Step 5 Search Engine Settings:  
Advanced:
no of results YES
wildcard YES
quoted length 35
include quote symb NO !
dots around YES
meta name = keywords yes, although there aren't any, I think
include meta name=rating NO

... all the way down
DC.Rights   NO
New window stuff -- unchanged
display description label NO !!  (there is no description meta tag...)
Display search again  NO (Search results open in a new window with links to search again)
"  Close window NO
... leave as default down to 
Include WC# Doctype  YES
Doctype declaration <!DOCTYPE html>
<meta tag to description    description
case sensitive   YES
max page unlimited
Follow URLs in Option Value=   NO NO NO (in case any are left...)
index app documents .. YES to both
Process meta robots NO  (there isn't one, anyway)

SORTING ORDER:
Title
URL
Description
Content (body text)

Description unchecked both sides.
quotes per page 3  (default), show count checked (default)

Step 6 Templates and Styles: specify Search & Found templates

Step 7: Font info: skip
Step 8: create indexes.  (go get a cuppa)
Step 9: View and Edit indexes (drink the cuppa, play a game)
Step 10: Finished:

DON'T DO ANYTHING, NO GAMES, NO MOVIES, UNTIL THE WINDOW SAYS "SMP successfully created..." otherwise you might get a popup saying there was a javascript error.  If this happens go back to step 8 and click GO to rebuild the indexes`

When you see "successfully created the 'search... then click Create Advanced Search page: Search Description box UNCHECKED, everything else is checked.
  