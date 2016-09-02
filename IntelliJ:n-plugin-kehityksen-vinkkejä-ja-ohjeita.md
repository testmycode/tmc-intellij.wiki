### Tietojen persistointi:

Tietojen persistointiin voi ottaa mallia esim. PersistentTmcSettings-luokasta.

Lisätietoa: http://www.jetbrains.org/intellij/sdk/docs/basics/persisting_state_of_components.html

### Nappien/toimintojen lisääminen käyttöliittymään
Nappien lisäämiseksi tarvitsee tehdä kaksi asiaa:

1. Tekemällä luokan (mieluusti `actions`-pakettiin), joka perii Intellij:n openapin `AnAction`-luokalta.

2. Napin määrittäminen "actionina" plugin.xml-tiedostoon, joka sijaitsee hakemistossa `tmc-plugin-intellij/resources/META-INF/`. Näitä voi ryhmitellä pistämällä `group`in sisälle.

Hieman samalla tavalla tapahtuu myös muunlaisten toimintojen lisääminen, esim. projektin avautuessa tapahtuu StartUpEvent-luokassa määritellyt toiminnot. StartUpEvent perii IntelliJ:n openapin `StartupActivity`-luokalta.

### Version muuttaminen
Tällä hetkellä pluginin versio on kolmessa paikassa tiedossa:
`SettingsTMC-luokka` (`fi.helsinki.cs.tmc.intellij.io`-paketissa)
`pom.xml`-tiedosto
`plugin.xml`-tiedosto (`tmc-plugin-intellij/resources/META-INF/`-hakemisto)

`plugin.xml`-tiedostossa määritelty versio on se, mikä näkyy käyttäjälle. SettingsTmc:n on se, mikä lähetetään TMC:lle tehtäviä tehdessä. Ainakin nämä kaksi kannattaa pitää ajan tasalla.

### plugin.xml-tiedosto ja sen rakenne
Tänne laitetaan kaikki halutut pluginin lisäämät tapahtumat. Mikäli jotakin halutaan persistoida, niin myös nämä pitää määrittää tänne.

Tiedostossa myös määritetään se, mitä käyttäjälle näkyy kun pluginia ladataan tai sen tietoja katsotaan plugins-asetuksista.

### Projektikansion rakenne
Projektin juuressa on perinteiset projektin tiedostot (.gitignoret, READMEt yms.), mutta näiden lisäksi on muutama IntelliJ:n oma juttu:

`out`-hakemisto: Tämä on gitissä ignoroitu, mutta paikallisesti jos projektin buildaa, tänne menee kompiloitu lähdekoodi.

`.idea`-hakemisto: Täällä on IntelliJ:n asetukset, plugin-projektin vaatimat riippuvuudet (jos Maveniin lisätään jotakin, niin IntelliJ lisää ne tänne automaattisesti).