<center><img src="DEX/logo.png" width="800"></center>

![Screenshot 2023-09-10 at 22-30-56 Muh Options](https://github.com/aliatiia/OptionsDEX/assets/42751398/c1a2ae22-2087-48c8-8590-c73db2b6c2b9)


# OptionsDEX
Entrega para el ETHWaterloo Hackathon 2019: https://devpost.com/software/muh-options

Nota sobre los tickers: poETH = put-option-ETH, por ejemplo.

Opciones de compra (call) y venta (put) peer-to-peer en Ethereum impulsadas por UMA y 0x. Generalmente, el usuario interactúa con una interfaz de emisión y/o de intercambio. En la página de Emisión (Issuance), el usuario puede crear una opción "put" o "call" sobre cualquier activo financiero que tenga un feed de precios. Por ejemplo, Alice puede crear una opción que diga "Me gustaría _tener la opción_ de comprar ETH a $200 dentro de 6 meses". Esa opción es un derivado tokenizado (ERC20) que se lista automáticamente en el DEX: la interfaz de intercambio (DEX = decentralized exchange). Una contraparte puede ver esa "opción" y satisfacerla, a cambio de una tarifa, por supuesto. Así, la contraparte "compra" esa opción, ganando efectivamente una tarifa mientras se compromete a entregar el ETH a Alice dentro de 6 meses.

Una opción "put" es lo contrario: Alice compra la opción de _vender_ un activo en algún momento del futuro.


## DEX:

### _Backend_:
`git clone https://github.com/0xProject/0x-launch-kit-backend`

`cd 0x-launch-kit-backend`

`vim .env` # editar esto: `RPC_URL="https://kovan.infura.io/v3/[`PUT YOUR INFURA KEY HERE`]`

`yarn start:js`

### _Frontend_:
(en otra pestaña de la terminal):

`git clone https://github.com/aliatiia/OptionsDEX`

`cd OptionsDEX`

`REACT_APP_RELAYER_URL="http://localhost:3000/v2" yarn start`

(nota: puede tardar hasta ~2 minutos)

Visite el DEX en `http://localhost:3001/` en su navegador.

## Issuance:
TODO: un frontend para acuñar nuevas opciones put/call (contrato factory modificado de UMA) y listarlas automáticamente en OptionsDEX
