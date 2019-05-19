Appunti sulle differenze tra un modulo ADRIFT 5 e un file di liberia.


-----

**Indice dei contenuti**

<!-- MarkdownTOC autolink="true" bracket="round" autoanchor="false" lowercase="only_ascii" uri_encoding="true" levels="1,2,3" -->

- [Introduzione](#introduzione)
- [Moduli](#moduli)
- [Librerie](#librerie)
- [Bug e Enhancements correlati](#bug-e-enhancements-correlati)
- [Link](#link)

<!-- /MarkdownTOC -->

-----

# Introduzione

Sia i moduli che le librerie sono file XML con estensione `.amf`, codificati in UTF-8 con BOM.

# Moduli

Un modulo ADRIFT (estensione `.amf`) contiene gli stessi dati di un file `.taf` ma in formato XML, anziché in formato binario compresso.

# Librerie

Un file di libreria è semplicemente un modulo ADRIFT da cui sono state rimosse le seguenti sezioni XML:

- `Title`
- `Author`
- `ShowExits`
- `Map`

Le prime tre sezioni si trovano all'inizio del file, mentre `Map` è collocata verso la fine.

Allo stato attuale, ADRIFT consente solamente di esportare l'intera avventura come modulo (menù __Export__ > __Module__), per cui la creazione di librerie richiede un intervento di editing manuale del file `.amf` esportato, per eleminare le sezioni di cui sopra.

L'implementazione della funzionalità ["Export To Library Module"][5504] è nella lista dei pending tasks di ADRIFT.

# Bug e Enhancements correlati

|  task # |    tipo   |           titolo          |    data    |
|---------|-----------|---------------------------|------------|
| [5504]  | bug fix   | Export To Library Module  | 2011/06/06 |
| [18928] | miglioria | Select libraries per game | 2014/02/25 |

# Link

- [ADRIFT 5.0 Manual]:
    + [Libraries]
    + [Modules]

<!-----------------------------------------------------------------------------
                               LINK REFERENZIALI
------------------------------------------------------------------------------>

[ADRIFT 5.0 Manual]: http://help.adrift.co "Vai al sito della documentazione online di ADRIFT 5"

[Libraries]: http://help.adrift.co/Libraries.html
[Modules]: http://help.adrift.co/Modules.html

[5504]: http://www.adrift.co/bug/5504 "bug 5504: Export To Library Module"
[18928]: http://www.adrift.co/bug/18928 "Enhancement 18928: Select libraries per game"

<!-- EOF -->
