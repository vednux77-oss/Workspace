# Workspace
# Vazifa: tepaga bannerga yangi 4-banner yani NFT ijarasi uchun chiroyli qilib bannner qil, va avto tulovni real ishlaydigann qilamiz yani api ni docs: API Hujjatlar
API Base URL
https://pay.vednux.uz/api
Nusxa
v17
Versiya
4
Metod
UZS
Valyuta
POST
https://pay.vednux.uz/api/checkout/create
Yangi to'lov buyurtma yaratadi. pay_amount noyob summa qaytaradi.
{
  "shop_id": "SHOP_ID",
  "shop_key": "SHOP_KEY",
  "amount": 10000,
  "comment": "Izoh",
  "return_url": "https://saytingiz.uz/success",
  "ttl": 15
}Nusxa
GET / POST
https://pay.vednux.uz/api/checkout/check
Buyurtma holatini tekshiradi. status: pending, paid, cancel, expired.
{
  "shop_id": "SHOP_ID",
  "shop_key": "SHOP_KEY",
  "order": "AT..."
}Nusxa
POST
https://pay.vednux.uz/api/checkout/cancel
Kutilayotgan orderni bekor qiladi.
{
  "shop_id": "SHOP_ID",
  "shop_key": "SHOP_KEY",
  "order": "AT..."
}Nusxa
GET / POST
https://pay.vednux.uz/api/checkout/info
Kassa ma'lumotlari, balans va holat.
{
  "shop_id": "SHOP_ID",
  "shop_key": "SHOP_KEY"
}Nusxa
{
  "status": "success",
  "data": {
    "shopId": "85690895",
    "shopName": "Mening dokonim",
    "shopStatus": "confirm",
    "bankProvider": "humo",
    "cardLast4": "9622",
    "balance": 150000,
    "phoneStatus": "connected"
  }
} , shop_id: 84901641 , shop_key: sk_44ea4f304283285a32eedfbc4321934f3308e4814422eabf , karta raqam: 5614681887071938 , mukammmal qilib ulab real ishlaydigan qiber, va SMM xizmatlar bulimini iconkasini yaxshiroq qil qiyshiq musr qilib quygansan sal chiroyliroq qil, va Nomer olish bulimini iconkasini telefon iconkasini sal juda ham salgina eniga qisqaroq qil kamgina , va Stars va Premium tizimini avtomatik qilmoqchiman shunga xaqiqiy uzimiz uchun api tizimi qila olamizmi yani men fragment.com ga ulamoqchiman lekin u rasmiy api bermas ekan shuni userbot orqalimi real ishlaydigan qila olamizmi buni xali xech nima qilmay tur taklifing bulsa ayt va qanday qilishimiz bizga nimalar kerak bulishini ham tushutur lekin xech nima qilma bu ish buyicha, va qolgan barcha narsani qil faqat frgament.cim ga integratsiyani qilmasdan fikringni ayt, unda qara 1-barcha xizmatlarni real ishlaydigan qil yani nft ijarasi , nomer olish, smm xizmatlar hammasi real ishlasin va Tulov kutilmoqda sahifasida Qolgan vaqt 00 : 00 turibdi nega buni tuzat va pastdagi Noyob summani aynan tulang tulov avtomatik aniqlanadi qsimi almashtir yani bunday yoz: To'lovni amalga oshirayotganda {miqdori} so'mdan 1 so'm ko'p yoki kam tashlamang. Aks holda bot to'lovingizni aniqlay olmaydi. , deb yoz {miqdorni urniga user kiritgan miqdor} ni quy, Karta egasi Arzon Stars service ni yani karta egasi qismini uzini tuliqolib tashla, va barcha Arzon Stars degan yozuvlarni VednuxPin qilib chiq xech qayerda qolib ketmasin, va bannerdagi 1 stars = 210 so'm ni 187 so'm qil va Telegram stars bulimidagi narxlarni ham yangila, va /admins commandini qushib sayt dizayniga moslab chiroyli qilib dashboard admin panel qil juda mukammmal bulsin dizayni xuddi hozirgi saytnikidek bulsin juda mukammmal juda kup funksiyalik bulsin, va admin panelga Stars API va Gift API bulimlarni qush bu yerdan userbot ulansin yani Stars API bulimiga Stars Premium xizmati uchun accaunt ulansin Gift API bulimini gift yuboruvchi accaunt uchun userbot ulansin mukammmal real ishlaydigan qiber hammasi real mukammmal ishlasin ,, gift api ham stars premium api ham real ishlasin dashboard mukammmal va boshqa narsalar ham admin paneldan tuliq ilovani boshqarib bulsin, hama narsani narxi foiz quyish usd kusi rub kursi, userlarni boshqarishhamma narsani boshqarib bulsin va hamma narsa real ishlasin mukammal qiber, bot token:8961578739:AAF43rob26QhAIC2IM2CIdC8cO0J-UuDWzo , admin: 8434492111
