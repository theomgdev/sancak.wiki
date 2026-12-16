<!-- sancak:dfb28672414bd634e692b85557b6e221df3dd48eca8b1ff47774fd6dd9e6a1cc -->
# Çarşı, üretim ve nakit akışı

## Bir sefer gerçekten kârlı mı?

Bir köyden 8 çuvalı 10’ar altına alıp 13’e sattığını varsay. Brüt fark 24 altın. Fazladan iki günlük yol 18 altın tutarsa geriye 6 kalır. Fiyatı ilk çuval üzerinden çarpmak yanıltır. Büyük alışverişlerde **toplam bedeli** kontrol et. Stok değiştikçe sonraki birimin fiyatı da değişebilir.

1. [Pazar cetveli ve imalat](https://github.com/theomgdev/sancak/wiki/Pazar) içinden kaynağı ve tüketiciyi eşleştir. İmalathanenin girdisini düzenli satan köyü, sonra ona yakın bir şehri seç.
2. Yük sınırını ve açlığını kontrol et. Pahalı malın ağırlık başına getirisi daha iyi olabilir. Kış, savaş ve kıtlık önceden bildiğin fiyatı değiştirebilir.
3. **B → Ticaret yolları** üzerinden düzenli bir hattın alım ve satım koşullarını gözden geçir. Depoda bırakılan stok, bölüğün yanındaki yükten ayrı izlenir. Yolun iki ucundan biri kapanırsa emirleri yeniden kontrol et.

## Parayı nereye bağlamalı?

| Tercih | Önce bak | Sonra izle |
| --- | --- | --- |
| Köy mülkü | Mevsimlik getiri ve masraf | Yağmadan sonra gereken onarım |
| Atölye | Hammadde fiyatı, çıktı talebi | Kâr ile sermayenin geri dönüşü |
| Kervan | Yoldaşın başka görevi ve yolun güvenliği | Yolculuk, kayıp ve gelir |
| Kervansaray | B → Kervansaray, kuruluş için 3600 altın | İşler ve yerel hareket |
| Vakıf | B → Vakıflar, yararlanacak yer | Halkın aldığı hizmet ve etkisi |

**Ahilik** sayfasında zanaat ve rütbeni takip et. Çırak, kalfa ve usta arasında ilerlerken hangi işin sayılacağını önce oku. Demircide işin malzeme ve bedelini, çıkacak eşyanın ağırlığını ve karakterin kuşanacağı yeri kontrol et. [Eşya ve ağırlık cetveli](https://github.com/theomgdev/sancak/wiki/Esya) katalog bedellerini gösterir.

## Sarraf

Borç süresi 8 hafta. Emanetin yalnızca ilk 4000 altınından haftalık pay hesaplanır. Borç ve emanet hesaplarını ayrı kontrol et. Gecikince tahsildar ve haciz aşamaları gelebilir. Borcu temerrüde düşürmek başka şehirde de 180 gün yeni kredi almanı engelleyebilir.

**Oyun kodu** · [trade](https://github.com/theomgdev/sancak/blob/main/src/ui/trade.js) · [smithy](https://github.com/theomgdev/sancak/blob/main/src/ui/smithy.js) · [economy](https://github.com/theomgdev/sancak/blob/main/src/sim/economy.js) · [merchant](https://github.com/theomgdev/sancak/blob/main/src/sim/merchant.js) · [guild](https://github.com/theomgdev/sancak/blob/main/src/sim/guild.js) · [lender](https://github.com/theomgdev/sancak/blob/main/src/sim/lender.js) · [homestead](https://github.com/theomgdev/sancak/blob/main/src/sim/homestead.js) · [saray](https://github.com/theomgdev/sancak/blob/main/src/sim/saray.js) · [endowment](https://github.com/theomgdev/sancak/blob/main/src/sim/endowment.js)
