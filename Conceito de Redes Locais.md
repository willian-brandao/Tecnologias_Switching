
# Conceitos de Redes Locais 

LAN ( loca area netork) = Rede local que inclui alguns dispositivos como computadores, servidores, roteadores, pontos de acesso sem fio e cabo de redes responsáveis pela conexão desses dispositivos. A LAN vai incluir disposistivos de um mesmo domínio de broadcast e um domínio de broadcast inclui todo o conjunto de todos os dipositivos conectados à LAN, de forma que quandos os dispositivos enviam um quadro de broadcast, todos os dispositivos dentro dessa rede ontém uma cópia do quadro. 

Quando se considera uma LAN sendo apenas um domínio de broadcast independente. Quando não se tem vlans criadas um switch considera todas interfaces no mesmo domínio de broadcast, ou seja, quando um quadro chega até esse swtich todas as interfaces irão recebê-lo. O contrário também acontece quando um dispositivo envia um quadro, todos os dispositivos recebem uma cópia desse dado. 

Para sanar o problema de segmentação de rede anteriormente, eram usados dois switches diferentes, porém com o recurso da criação de VLANS, apenas um swtich pode atingir os mesmos objetivos de design de rede e criar dois domínios de broadcast, sem a necessidade de adquirir mais swtiches para isso. Com o recurso de VLANs, um switch pode configurar algumas interfaces em um domínio de broadcast e algumas em outro domínio, assim criando vários domínios diferentes. Esses domínios de broadcasts criados pelo switch são chamados de LANs Virtuais (VLAN). 

As melhorias com uso de VLANs são evidentes, por exemplo, um broadcast enviado por um host em uma VLAN será recebido e processado por todos os outros hosts que recebem um único quadro broadcast, assim diminui o número de hosts que desperdiçam esforço processando transmissões desnecessárias, fazendo com que os dispositivos de rede intermediários, como os switches, desperdiçando recurso de máquina. a segmentação reduz riscos de segurança, porque apenas os hosts recebem os quadros, evitandoa assim que hosts mal intencionados cheguem a esses pacotes.  Além disso, quando se segmentam as redes, o mapeamento de endereços e o gerenciamento de dispositivos se tornam melhorados.

### Razões para criar domínios de broadcast menores(VLANs):

* Reduzir a sobrecarga da CPU em cada dispositivo;
* Reduzir riscos de segurança;
* Melhorar a segurança dos hosts que enviam dados confidenciais;
* Criar designs mais flexíveis que agrupem usuáros por departamento ou por grupos que funcionem juntos;
* Melhorar o gerenciamento e resolver problemas mais rapidamente;
* Reduzir a carga de trabalho do Spanning Tree Protocol(STP), limitando uma vlan a comutador de acesso único.


## Configuração de VLANs e Trunks

A configuração de vlans é basicamente criar um identificador e depois associa-lo a um interface da porta do swtich que irá pertencer. Em uma rede que possui diversos switches, tem que considerar conceitos adicionais sobre como encaminhar o tráfego entre os switches. Ao usar VLANs em redes com vários swtiches interconectados, os swtiches precisam utilizar o entroncamento (trunk) de VLAN nos links entre os switches. Nessa trunks, os swtiches usam o processo de tagueamento, caso tenham várias vlans, assim, o switch tagueia o quadro antes de enviar ao destino pela trunk. O cabeçalho dessa comunicação inclui um campo de identificação de VLAN para que o swtich de envio possa associar o quadro de um id de vlan em particular e comutador de recepção possa saber que a vlan que o quadro pertence.

<img width="930" height="614" alt="image" src="https://github.com/user-attachments/assets/44e44859-de9f-4763-8a98-43fae9638d2f" />

O conceito de porta trunk não é utilizado em outros fabricantes além da cisco. A porta trunk indica uma interface que passará vários frames de VLANs devidamente marcados. 

## Marcação de VLAN

Quando se cria uma conexão entre switches por meio de uma porta trunk, ele suporta tantas vlans que forem necessárias, e mesmo assim, mantendo o tráfego de casa vlan separada, como se fosse uma multiplexação de canais. O quadros não alcançam os dispositivos de outra VLAN, porque eles usam o número da vlan como identificador. Esse tipo de marcação é indexado entre os dispositivos que são capazes de lê-los. Os comutadores são resposnsáveis por incluir e retirar essas tags dos quadros de VLAN. 

