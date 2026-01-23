# Uporaba LLM alata

Ova sekcija navodi sve slučajeve u kojima su upotrijebljeni LLM alati, njihove prednosti, te pojedinosti o načinu korištenja.

## Ispravak pravopisnih i jezičnih pogrešaka u Wiki sekciji

Google Gemini 2.5 Flash upotrijebljen je za ispravak jezičnih i pravopisnih pogrešaka u Wikiju.
Alat je omogućio automatsko prepoznavanje gramatičkih nepravilnosti, te neusklađenosti u stilu pisanja. Korištenjem ovakvog sustava znatno je smanjeno vrijeme potrebno za lekturu, a osigurana je i viša razina jezične preciznosti. Uporaba alata nipošto ne utječe na razvijanje sposobnosti pisanje dokumentacije, već ubrzava postupak lektoriranja kakav pružaju servisi poput ispravi.me

## Automatski PR Code Review

GitHub Copilot konfiguriran je da pruža automatski Code Review unutar svakoga Pull Requesta.
Sustav analizira prijavljene promjene u kodu, predlaže optimizacije, upozorava na potencijalne logičke ili sigurnosne nedostatke, te osigurava usklađenost s postojećim standardima. Ovakav je pristup u zadnje vrijeme postao djelom standarne prakse, te nipošto ne utječe negativno na osnovne ciljeva projekta.



## Ispravak konflikata tijekom merganja PR-ova

GitHub Copilot (Claude Opus 4.5 agent) korišten je za automatizirani ispravak konflikata prilikom merganja PR-ova. Ta se primjena nije pokazala osobito uspješnom te je izazvala više problema nego koristi, izvođenjem rebasea koji je uništio velik dio koda. Većina je štete oporavljena pomoću alata `git reflog` i `git fsck`, ali je svejedno izvučena pouka o korištenju agentskih LLM alata. Posljedično, svi kasniji PR-ovi obrađeni su ručno.

## Pisanje komentara

Dio komentara napisan je pomoću lokalnog JetBrains single-line autocomplete LLM-a koji je omogućio brzo umetanje korisnih simbola (poput strelica, headera i sličnog) u svrhu boljeg stiliziranja komentara te veće preglednosti.

## Ispravak bugova

Za pronalaženje bugova (prvenstveno), te njihov ispravak (u manjoj mjeri), korišten je GitHub Copilot (Claude Opus 4.5 i GPT Codex) u agentskom načinu rada. Ti su alati zgodni za brzo pronalaženje nesukladnosti između različitih komponenti koje su kreirali različiti članovi tima. Manje su bili korisni za ispravke te su često unosili dodatne probleme, pa je njihova uporaba svedena prvenstveno na detekciju nesukladnosti (najčešće u REST–React prikazu), a ne na njihov ispravak.

## Test dokumentacija

Većina opisa testnih slučajeva napisana je ručno, no u nedostatku vremena manji je dio generiran pomoću modela GPT-5.2 na temelju:

* prošlih opisa
* koda testnih slučajeva
* izlaza Django testnog alata

Nažalost, zbog nedostatka vremena odlučili smo se za ovaj pristup kako bismo smanjili mogućnost pogrešaka (nakon problema s prvom predajom). Napisali smo veći broj testova koji su bili posebno korisni za otkrivanje grešaka i nesukladnosti koje bi se teško detektirale ručnim ispitivanjem u web pregledniku. Alternativa je bila opisati samo dio testova, no s obzirom na njihovu repetitivnu narav, za manji dio testova upotrijebljen je LLM alat, koji je prikladan za takve zadatke. Budući da je većina testova ipak opisana ručno, nije se smatralo da bi se time ugrozila neka komponenta.


