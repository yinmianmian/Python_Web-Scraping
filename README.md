# Python_Web-Scraping
Use Python to crawl, clean and structure web page data, generate HTML data tables, and use them for data collation and analysis report display.
[Provinces de chine.py](https://github.com/user-attachments/files/24802283/Provinces.de.chine.py)
import urllib.request #utilisation du module beautifulSOUP qui va parser le contenue html qui derit les pages web
from urllib.parse import quote,urljoin #utilisaton du module urllib pour que python se connect à un serveur web
from bs4 import BeautifulSoup #installer le module bs4
url = 'https://fr.wikipedia.org/wiki/Provinces_de_Chine' #le site sur lequel on cherche les informations
encoded_url = quote(url, safe=":/")
page = urllib.request.urlopen(encoded_url)
structure = BeautifulSoup(page, "html.parser")
fichier=open("Provinces de Chine.html","w",encoding="utf-8")
fichier.write("<html>\n<head>\n<style>p{color:black}</style>\n</head>")
fichier.write("<head><meta charset='utf8'></head>")
fichier.write("<body>")

#on cherche les paragraphs
paragraphs = structure.findAll("p")
paragraph1 = paragraphs[0].text.strip()
paragraph2 = paragraphs[1].text.strip()
paragraph3 = paragraphs[2].text.strip()
fichier.write('<p style="font-size:36px;font-weight:bold;">Provinces de Chine</p >')  # Titre
fichier.write(f'<p style="font-size:18px;">{paragraph1}</p >')
fichier.write(f'<p style="font-size:18px;">{paragraph2}</p >')
fichier.write(f'<p style="font-size:18px;">{paragraph3}</p >')

#on cherche une image
target_part = "RP_Chine_administrative2.jpg" #on veut chercher une photo dont le src est "RP_Chine_administrative2.jpg"
images = structure.find_all("img")#on cherche ce qu'on a besoin parmi tous les photos,
for img in images:
    src = img.get("src")  # il faut savoir 'src' de la photo
    if src and target_part in src:  # on vérifie s'il y a src qu'on veut
        image_url = urljoin(url, src)
if image_url:
    fichier.write(f'<img src="{image_url}">')#on affiche ce qu'on a trouvé sur le web
fichier.write("<table border style='width:218px;height:218px;margin:auto'><caption style='font-size:18px; font-weight:bold; margin-bottom:10px;'>Liste des divisions de niveau provincial</caption>") #on désigne notre tableau
fichier.write("<tr>")
fichier.write("<td>Nom</td><td>Superficie</td><td>Population</td>")
fichier.write("</tr>")
# maintenant on commence à chercher les information du tableau
tableau = structure.find("table", class_="wikitable") #on a besoin qu'un tableau de ce t page, du coup,il faut pas chercher tous les tableau
lignes=tableau.findAll("tr")
for ligne in lignes[1:]: # on a pas besoin d'entete, du coup; il faut commencer à partir du première ligne
    cellules=ligne.findAll("td")
    Nom=cellules[0].text #Nom se situe à la 0 cellule
    Superficie=cellules[6].text#Superficie se situe à la 6ème cellule
    Population=cellules[7].text#Population se situe à la 7ème cellule
    fichier.write(f"<tr><td>{Nom}</td><td>{Superficie}</td><td>{Population}</td></tr>")
fichier.write("</table>")
fichier.write("<br><br>")  # Insérer deux lignes vides
fichier.write('<p style="color:#8B5E3C; font-size:24px; font-weight:bold">Quatre Municipalités</p>')
# 4 buttons
fichier.write('<a href="Pekin.html"><button style=background-color:lavender>Pékin</button></a>\n')
fichier.write('<a href="Tianjin.html"><button style=background-color:lavender >Tianjin</button></a>\n')
fichier.write('<a href="shanghai.html"><button style=background-color:lavender >Shanghai</button></a>\n')
fichier.write('<a href="chongqing.html"><button style=background-color:lavender >Chongqing</button></a>\n')

fichier.write("<body>")
fichier.write("<html>")
fichier.close()
