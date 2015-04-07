### roadmap/ todo

* ~~bare repository~~
* ~~variable page titles~~
* ~~favicon~~
* ~~save band info~~
* ~~edit links in directory~~
* ~~implement "delete" on edit page~~
* ~~"create link" on directory page~~
* ~~separate content from cms~~
* ~~new repository without credentials~~
* ~~release to github~~
* ~~image mapper~~
* ~~back to entity getters and setters (to allow for image uploads) -> nope -> mapper handles images~~
* ~~doxygen~~
* ~~on unknown id on edit page > create (also show in title)~~
* ~~parent exception class~~

* field class for mapper
* move specific edit page logic to specific mappers
* pass attributes as arrays to html::methods
* common sql schemas
* depage-form bug? class "depage-form "
* select band page names (url)

* facebook import
  *     updater class
  *     pick bands (load events from facebook)
  *     import
    *         event
      *             picture
      *             updated time
    *         venue
      *             address
      *             link
    *         band
    *             updated time
  *     cron
  *     image title import
  * pages
    *     backend
      *         event checkbox (facebook update)
    *     login
    *     homepage event view
      *         filter events (hide passed events)
      *         sort home events by date
    *     band page
    *     impreѕsum
    *     about page
    *     piwik
  * database
    *     $stmt->bindParam(':id', $_POST['id'], PDO::PARAM_INT);
    *     save last person/actor to touch object
  *     link events to bands
* html
  *     image alt
  *     band menu
  *     format links, email addresses etc.
  *     main menu
  *     fade shortInfo
  *     link fade on mouseover
  *     email obfuscation
  *     home-link
  *     omit duplicate emails
  *     force white background
  *     german date format

### 3.0 LIVE !!! YAY !!!

* logging
* ssl
* news page
* kalender page
* cache
* responsive css
* automated backup

### 3.1 ...

* band news
* printable kalender page (pdf)
* bh friends page
* import ticketlink
* multiple venue websites
* seo
* venue link
* merch store
* gig history
* wiki
* forum
* spaßtag countdown
* veranstalter datenbank (DATASTRUCTURE!!! person->role)
* event countdown (automatic)
* remember locations
* maps link on event page
* events at venue (past and future) (list "least frequently played" venues) / (query engine!!!!!!?)
* person availability, calculated by band calendar
* kontaktformular
* tweet news and concerts
* ticketsystem (für ags, temporäre gruppen für aufgaben)
