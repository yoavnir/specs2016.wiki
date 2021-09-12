This page lists the two kinds of string functions: those that process the current record, and those that process an input string.

One of the goals of version 0.9 is to reduce duplication by making string functions that accept an input string, treat an elided input string as though it gets the current record, so if `length(s)` returns the length of the string `s`, then `length()` with the first and only argument elided will return the length of the current record, just as if it defaults to `length(record()))`.

So, without further ado, here's the list of functions that work on the current record:
|function|what it does|equivalent with string arg|
|--------|------------|--------------------------|
| record() | returns the entire record | n/a |
| wordcount() | returns count of words | words() |
| wordstart(i) | returns the starting position of the _i_-th word | wordindex() |
| wordend(i) | returns the ending position of the _i_-th word | - |
| wordlen(i) | returns the length of the _i_-th word | wordlength() |
| word(i) | returns the _i_-th word | - |
| wordrange(i,j) | returns a substring of the record starting with the _i_-th word and ending with the _j_-th | - |
| fieldcount() | returns count of fields | - |
| fieldstart(i) | returns the starting position of the _i_-th field | - |
| fieldend(i) | returns the ending position of the _i_-th field | - |
| fieldlen(i) | returns the length of the _i_-th field | - |
| field(i) | returns the _i_-th field | - |
| fieldrange(i,j) | returns a substring of the record starting with the _i_-th field and ending with the _j_-th | - |
| range(i,j) | returns a substring of the record starting with the _i_-th character and ending with the _j_-th | - |
| wordwith(substr) | returns a word that contains the substring _substr_ | - |
| wordwithidx(substr) | returns the index of a word that contains the substring _substr_ | - |
| fieldwith(substr) | returns a field that contains the substring _substr_ | - |
| fieldwithidx(substr) | returns the index of a field that contains the substring _substr_ | - |
| xrange(s,e) | Returns a string composed of all the characters in the string between _s_ and _e_ inclusive | - |

Functions that work on an input string:
|Function|What it does|Default for `str`|Equivalent|
|--------|------------|-----------------|----------|
| substr(str,start,length) | returns a substring of str | current record | - |
| pos(needle,str) | returns position of needle within str | current record | - |
| lastpos(needle,str) | returns the last position of needle within str | current record | - |
| includes(str, needle...) | returns TRUE if str contains _any_ needle | current record | - |
| includesall(str, needle...) | returns TRUE if str contains _all_ needles | current record | - |
