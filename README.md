# tomasespinoza
genero = input("ingresa tu genero musical fav:  ")
titulo = input("Ingrese el titulo del album a buscar: ").strip()
artista = input("Ingrese el nombre del artista:  ").strip()
año_lanzamiento = input("Ingrese en que año salio:  ").strip()
sello_discografico = input("Ingese el sello discografico del album:  ").strip()
es_nacional = input("Ingresa la nacionalidad del album:  ")
precio = input("Ingrese el precio del album en pesos: ").isdigit()
copias = input("Ingrese la cantiadad de copias disponibles: ")
albumes = {
    'AL001': ['Noche Eterna', 'Dark Room', 'Rock', '2020','NightLabel', False ],
    'AL002': ['pop hits 2022','Varios', 'pop','2022','Globalbeats',False],
    'AL003': ['Alma latina','C.reyes','salsa','2019','Ritmovivo',True],
    'AL004': ['Jazz en casa','The Blue Trio','jazz','2021','Bluenote',True],
    'AL005': ['Electronica 5.0','DJ Phantom','electronica','2023','Wavesound',False],
}

catalogo = {
    'AL001': [9990, 8],
    'AL002': [11990, 0],
    'AL003': [7990, 15],
    'Al004': [9990, 4],
    'AL005': [13990, 2],
}

def menu():
    print("-------MENU-------")
    print("1. Copias por genero")
    print("2. Busqueda de albumes por rango de precio")
    print("3. Actulizar precio de album")
    print("4. Agregar album")
    print("5. eliminar album")
    print("6. Salir")
    print("------------------")
def verificar_genero(genero):
    if genero != "Rock" or "jazz" or "electronica":
        print()
def busqueda_precio(albumes, catalogo,genero):
    print("")
def buscar_codigo(diccionario,codigo):

 def Actualizar_precio(albumes,catalogo,codigo,busqueda_precio):
    print("")   
def agrega_album(albumes,catalogo,genero, artistas):
    print()
def busca_codigo(diccionario,codigo):
