# Svör við spurningum.
## 5.1 Pushbutton (Digital Input)
1. Hverju myndi það breyta ef við myndum tengja viðnám í 5V í staðinn fyrir jörð (GND)?
* Svar: Þá myndi ekki kveikna á henni vegna þess að það myndast ekki hringrás.
2. Afhverju þarf pinni 2 að vera tengdur við jörð?
* Svar: Vegna þess að þegar það er ýtt á takann tekur pinni 2 inn 5V án alls viðnáms. 
3. Breyttu kóðanum þannig að með takkann þá ser slökkt á LED ljósi sem myndi annars lýsa stöðugt.
* Svar: Breytti „if (buttonstate == HIGH)“ í „if(buttonstate == LOW)“

## 5.2 Potentiometer (Analog Input)
1.  Arduino er með 10 bita analog to digital converter (ADC). Hvernig virkar ADC og hvaða gildi er verið að vinna með?
* Svar: Hann breytir inkomandi merki sem er á bilinu 0V til 5V í númer á bilinu 0-1023.
2. Hvað gerist ef við tengjum digital skynjara við analog pinna?
* Svar: Þá breytist aldrei neitt, peran er alltaf kveikt á með veikum straum vegna þess að gildið er ekki nógu hátt.
##  5.3 Using the Serial Monitor
3.  Hvað þýðir 9600 baud í Serial.begin(9600) og hvað gerist ef þú breytir gildinu?
* Svar: Það er defultið fyrir Arduino og prentar í rauninni ekkert. Ef þú breytir því þá fer einhvað að gerast.
## 5.4 Photorestistor (Analog Input)
1. Útskýrðu færibreyturnar og gildin í map fallinu. Afhverju þarf úttakið í analogWrite að vera á bilinu 0-255?
analogWrite(9, map(sensorValue, 0, 1023, 0, 255));
* Svar: 0 þýðir að það er alltaf slökkt á peruni en 255 þýðir alltaf kveikt svo er rúllað þar á milli og peran gerir kúnstir
