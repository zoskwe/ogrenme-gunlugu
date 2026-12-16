# .gitignore dosyası ne işe yarar?

## Nerede karşılaştım?
Bir ders projesini GitHub'a yüklerken içine yanlışlıkla geçici dosyaların
(`__pycache__` klasörü) da eklendiğini fark ettim.

## Ne öğrendim?
`.gitignore`, Git'e hangi dosya ve klasörleri takip etmemesi gerektiğini
söyleyen bir metin dosyasıdır. Her satıra bir kural yazılır. Böylece
gereksiz ya da gizli kalması gereken dosyalar depoya girmez.

## Örnek
```
__pycache__/
*.log
```
Bu iki satır, `__pycache__` klasörünü ve uzantısı `.log` olan tüm
dosyaları Git'in dışında bırakır.

## Kaynak
[gitignore Documentation](https://git-scm.com/docs/gitignore)
