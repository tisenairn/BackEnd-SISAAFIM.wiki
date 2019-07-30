


***

# Glossário de valores das enumerações:

## Introdução
  Visto que algumas entidades que serão tratadas no sistema, possuem atributos com valores predefinidos, por exemplo, um imóvel possui duas naturezas: Predial ou Territorial, estas, podem ser enumeradas, isto quer dizer que, a palavra "Predial" estará intrinsecamente relacionada com o valor inteiro 0, por conseguinte, a palavra Territorial relacionar-se-á com o valor de número 1; baseado nisto, decidimos demarcá-los com enumeradores. Esta abordagem nos traz mais performance, um ganho exponencial nas transações do banco de dados.
O documento a seguir deverá auxiliar a utilizar estes valores enumeradores e conhecer os valores enumerados.

## Sumário
### atributos que deverão ser enumerados:
## Imóvel:
* [Natureza](#natureza);
* [Loteamento;](#loteamento)
* [Endereço do Imóvel:](#endereço-do-imóvel)
  - Tipo de Subunidade;
  - Bairro;
  - Edifício;
* [Informações da Unidade:](#informações-da-unidade)
  - Limitação;
  - Patrimônio;
* [Informações da Edificação:](#informações-da-edificação)
  - Tipo de Imóvel;
  - Tipo de Estrutura;
  - Utilização do Imóvel;
  - Padrão de Qualidade;
* [Informações do Terreno:](#informações-do-terreno)
  - Pedologia;
  - Topografia;
  - Estado de Conservação;
  - Situação do Terreno;

***

#### O modelo abaixo descreve como as enumerações se comportam na API e o que, cada valor inteiro (enumerador) representa como valor enumerado (String).

> Layout de Formatação do Glossário:

<**valor-enumerador**> - <`String-formatada-no-padrão-do-sistema/Valor enumerado`>

> [FAQ] - Quanto a interpretação da formatação do Glossário:

> O que é "<>"? Indica a posição onde está localizado o item descrito, serve apenas para exemplificar o formato.

> O que é o valor enumerador? É o valor no qual a API do sistema se encarrega de atribuir, este que enumera o valor do <String-formatada-no-padrão-do-sistema/Valor enumerado> - Está em negrito;

> O que é o String-formatada-no-padrão-do-sistema/Valor enumerado? é o nome que foi estabelecido na API, este, não pode conter, símbolos ou acentuações. Está em grifado;

***

## `Imóvel`:

### `Natureza`:
**0** - `PREDIAL,`__
**1** - `TERRITORIAL;`__

### `Loteamento`:
**0** - `CENTRO,`__
**1** - `SANTO_ANTONIO_DO_POTENGI,`__
**2** - `REGOMOLEIRO,`__
**3** - `NOVO_AMARANTE,`__
**4** - `JARDIM_LOLA,`__
**5** - `CONJUNTO_AMARANTE,`__
**6** - `GOLANDIM,`__
**7** - `DESM_RAVENNA_II,`__
**8** - `NEBRASKA,`__
**9** - `SANTA_LUZIA,`__
**10** - `PARQUE_DAS_CERAMICAS,`__
**11** - `ALMEIDAO,`__
**12** - `SAMBURA,`__
**13** - `SAMBURA_II,`__
**14** - `CANAA,`__
**15** - `PARQUE_DOS_SONHOS,`__
**16** - `CONJ_MONTE_LIBANO,`__
**17** - `SOL_NASCENTE,`__
**18** - `SAO_FRANCISCO_II,`__
**19** - `PARQUE_DOS_EUCALIPTOS,`__
**20** - `CONJUNTO_RES_PARQUE_DOS_COQUEIROS,`__
**21** - `JARDIM_LEBLOM,`__
**22** - `GIZELDA_CAMARA,`__
**23** - `BELA_VISTA,`__
**24** - `PATAMAR_I,`__
**25** - `PATAMAR_II,`__
**26** - `VEGA,`__
**27** - `CONJUNTO_PROLAR,`__
**28** - `ALAMEDA_POTIGUAR,`__
**29** - `CONJUNTO_ALAMEDA_,`__
**30** - `SAO_DOMINGOS,`__
**31** - `SAO_FRANCISCO_I,`__
**32** - `CAPINHACU,`__
**33** - `CONJUNTO_RES_MORADA_ESPACO_ABERTO,`__
**34** - `LISBOA,`__
**35** - `PARQUE_IGARACU,`__
**36** - `SANTO_ANTONIO,`__
**37** - `ESPLANADA,`__
**38** - `REGOMOLEIRO_LOT,`__
**39** - `ESPLANADA_II,`__
**40** - `PARQUE_MONTE_LIBANO_LOT,`__
**41** - `VILA_SAO_JORGE,`__
**42** - `BELO_HORIZONTE,`__
**43** - `JARDIM_REDENCAO,`__
**44** - `NOVO_JARDIM_REDENCAO_I,`__
**45** - `NOVO_JARDIM_REDENCAO_II,`__
**46** - `NOVA_ZELANDIA,`__
**47** - `PARQUE_INDUSTRIAL,`__
**48** - `CAMPO_BELO,`__
**49** - `BOA_VISTA_I,`__
**50** - `BOA_VISTA_II,`__
**51** - `BOA_VISTA_III,`__
**52** - `JARDIM_,`__
**53** - `JARDIM_BRASIL,`__
**54** - `JARDIM_FRANCESA,`__
**55** - `SAO_PEDRO_NOVO_AMARANTE,`__
**56** - `SAO_PEDROSTO_ANT,`__
**57** - `MANOEL_BEZERRA_NOVO_AMARAN,`__
**58** - `VILA_PARAISO,`__
**59** - `JOAO_ANGELO_DA_FONSECA,`__
**60** - `PARQUE_MONTE_LIBANO,`__
**61** - `MONTE_LIBANO_II,`__
**62** - `CONJUNTO_REGO_MOLEIRO_III,`__
**63** - `PADRE_JOAO_MARIA_BARREIROS,`__
**64** - `SAO_FRANCISCO_III,`__
**65** - `NOVO_SAO_GONCALO,`__
**66** - `ALTO_DE_SAO_GONCALO,`__
**67** - `ALTO_DAS_COLINAS,`__
**68** - `SANTA_TEREZINHA_I,`__
**69** - `SANTA_TEREZINHA_II,`__
**70** - `SANTA_TEREZINHA_III,`__
**71** - `NOVA_ALVORADA,`__
**72** - `RECANTO,`__
**73** - `REGO_MOLEIRO_I,`__
**74** - `REGO_MOLEIRO_II,`__
**75** - `NOVA_ZELANDIA_II,`__
**76** - `GANCHO,`__
**77** - `PLANALTO,`__
**78** - `TEREZA_G_DA_SILVA,`__
**79** - `NOVO_MILENIO,`__
**80** - `HORIZONTE,`__
**81** - `SAO_CARLOS,`__
**82** - `PARQUE_DAS_ROSAS,`__
**83** - `ENCANTO,`__
**84** - `BARREIROS,`__
**85** - `OLHO_D_AGUA_DO_CARRILHO,`__
**86** - `MORADA_ESPACO_ABERTO,`__
**87** - `JARDIM_BELO_HORIZONTE,`__
**88** - `MASSARANDUBA_ZONA_EXP_URBANA,`__
**89** - `DT_INDUSTRIAL,`__
**90** - `PASSAGEM_DA_VILA,`__
**91** - `AMARANTE,`__
**92** - `JARDIM_PETROPOLIS_SETOR_A,`__
**93** - `CONJUNTO_IPE_AMARANTE,`__
**94** - `LAGOA_AZUL_LOT,`__
**95** - `GUANDUBA,`__
**96** - `NOVA_MARBELLA,`__
**97** - `SAO_JOSE,`__
**98** - `SERRINHA,`__
**99** - `CAMPOS_VERDES_BOULEVARD,`__
**100** - `CIDADE_DAS_FLORES,`__
**101** - `PLAZA_GARDENS,`__
**102** - `CIDADE_DAS_ROSAS,`__
**103** - `DESM_PORTO_BELLO,`__
**104** - `DESM_CAMPOS_VERDES_FASE_I,`__
**105** - `DESM_CAMPOS_VERDES_FASE_II,`__
**106** - `SOLAR_DOS_IPES,`__
**107** - `DESM_RAVENNA_I,`__
**108** - `JUNCARA,`__
**109** - `GUAJIRU,`__
**110** - `DESM_ARUANA,`__
**111** - `DESM_RAVENNA_III,`__
**112** - `DESM_MONTEZANO_GLEBA_17,`__
**113** - `DESM_RENATO_BANDEIRA,`__
**114** - `DESM_MIRANTE_DO_SOL_I,`__
**115** - `DESM_MIRANTE_DO_SOL_II,`__
**116** - `DESM_MIRANTE_DO_SOL_III,`__
**117** - `DESM_MIRANTE_DO_SOL_IV,`__
**118** - `DESM_BOSQUE_DOS_COQUEIROS,`__
**119** - `COQUEIROS,`__
**120** - `PAU_FERRO,`__
**121** - `MILHARADA,`__
**122** - `BRASIL_RESID_JOMAR_ALECRIM,`__
**123** - `LAGOA_AZUL,`__
**124** - `BRASIL_RESID_LUIZA_QUEIROZ,`__
**125** - `GREEN_PARK,`__
**126** - `BURITI,`__
**127** - `PARK_BOULEVARD,`__
**128** - `JARDIM_PETROPOLIS_SETOR_B,`__
**129** - `CHACARA_BEIJA_FLOR,`__
**130** - `SANTA_LUCIA,`__
**131** - `BOSQUE_DAS_LEUCENAS,`__
**132** - `PARQUE_AMARANTE,`__
**133** - `FLORIDA_PARK,`__
**134** - `CISPLATINA,`__
**135** - `JARDIM_PETROPOLIS_SETOR_C,`__
**136** - `CIDADE_DAS_FLORES_II,`__
**137** - `DESM_JOANA_MARQUES,`__
**138** - `RECANTO_DAS_PALMEIRAS,`__
**139** - `CIDADE_DAS_ROSAS_II,`__
**140** - `JARDIM_PLANALTO,`__
**141** - `JACAREPAGUA,`__
**142** - `RECANTO_DOS_PASSAROS,`__
**143** - `FLORES_DO_CAMPO,`__
**144** - `GENOVA,`__
**145** - `FLORES_DO_CAMPO_II,`__
**146** - `POTENGI,`__
**147** - `NOVO_HORIZONTE,`__
**148** - `OLHO_DAGUA_DO_CHAPEU,`__
**149** - `CONJUNTO_HABITACIONAL_DE_TODOS,`__
**150** - `RIO_DA_PRATA,`__
**151** - `VISTA_DO_ALTO_TRIGUEIROS,`__
**152** - `BOSQUE_RESIDENCIAL_NATAL_NORTE,`__
**153** - `SANTA_BEATRIZ,`__
**154** - `JARDIM_BOTANICO,`__
**155** - `BELA_VISTA_EXPANSAO_URBANA,`__
**156** - `BELO_MONTE,`__
**157** - `CALIFORNIA,`__
**158** - `BOSQUE_DAS_TULIPAS,`__
**159** - `CATAMBOEIRA,`__
**160** - `MIRANTES_DA_LAGOA,`__
**161** - `DESM_VILLAGE,`__
**162** - `SAO_FRANCISCO,`__
**163** - `CONJUNTO_DE_TODOS,`__
**164** - `CHA_DO_MORENO,`__
**165** - `PARQUE_DAS_ANDORINHAS,`__
**166** - `JARDIM_ARVOREDO,`__
**167** - `DESM_JARDIM_PETROPOLIS,`__
**168** - `ALAGADICO_GRANDE,`__
**169** - `SANTA_HELENA,`__
**170** - `RIACHO_DO_MEIO,`__
**171** - `CIDADE_JARDIM,`__
**172** - `DESM_ALTO_DA_LAGOA,`__
**173** - `OLHO_DAGUA_DOS_LUCAS,`__
**174** - `RESIDENCIAL_ARAUCARIA,`__
**175** - `RESIDENCIAL_FLAMBOYANT,`__
**176** - `DESM_IGARACU_I,`__
**177** - `DESM_LOTES_01_AO_51,`__
**178** - `KERME_SOL,`__
**179** - `LAGOA_DE_PEDRAS,`__
**180** - `FAZENDA_PEQUECABA,`__
**181** - `FAZENDA_MILHARADA,`__
**182** - `RESIDENCIAL_PADRE_JOAO_MARIA,`__
**183** - `DESM_MASSARANDUBA,`__
**184** - `SOLAR_DO_POTENGI,`__
**185** - `LOTEAMENTO_VILA_SAO_JORGE_ESPECIAL,`__
**186** - `GRANJA_REGINA_LUCIA,`__
**187** - `GENIPAPO,`__
**188** - `SANTA_TEREZINHA,`__
**189** - `FAZENDA_JACOBINA,`__
**190** - `FLORIDA_PARK_II,`__
**191** - `DESM_GUAGIRUMIRIM_XINGU,`__
**192** - `SERRINHA_DE_CIMA,`__
**193** - `BARRO_DURO,`__
**194** - `PADRE_JOAO_MARIA,`__
**195** - `ESPLANADA_JARDIM,`__
**196** - `JARDIM_SETE_CASCOS,`__
**197** - `IGREJA_NOVA,`__
**198** - `CAPELA_SAO_JOSE,`__
**199** - `POCO_DE_PEDRA,`__
**200** - `COND_RES_SAO_GONCALO,`__
**201** - `SMART_CITY_NATAL,`__
**202** - `ALTO_PLANO,`__
**203** - `SANTOS_DUMONT,`__
**204** - `MIRANTE_DA_LAGOA_ML2,`__
**205** - `SITIO_OITEIROS,`__
**206** - `DESM_SANTA_HELENA,`__
**207** - `DESM_LISBOA,`__
**208** - `NOVA_MARBELLA_II,`__
**209** - `URUACU,`__
**210** - `PAJUCARA,`__
**211** - `BOSQUE_RESIDENCIAL;`__

### `Endereço do Imóvel`:
#### `Tipo de Subunidade`:

**0** - `ANDAR,`__
**1** - `ANEXO,`__
**2** - `APARTAMENTO,`__
**3** - `BOX,`__
**4** - `CASA,`__
**5** - `CHALE,`__
**6** - `CINEMA,`__
**7** - `CLINICA,`__
**8** - `CLUBE,`__
**9** - `COMERCIAL,`__
**10** - `COMPARTIMENTO,`__
**11** - `CONJUNTO,`__
**12** - `DEPOSITO,`__
**13** - `DUPLEX,`__
**14** - `ED_ESPECIAL,`__
**15** - `ESCOLA,`__
**16** - `FINANCEIRA,`__
**17** - `GALPAO,`__
**18** - `GARAGEM,`__
**19** - `GLEBA,`__
**20** - `HOSPITAL,`__
**21** - `HOTEL,`__
**22** - `INDUSTRIA,`__
**23** - `JUNTO,`__
**24** - `LOJA,`__
**25** - `LOTE,`__
**26** - `ONDE_EXISTIU,`__
**27** - `P_POSTERIOR,`__
**28** - `PAVIMENTO,`__
**29** - `PRACA,`__
**30** - `QUADRA,`__
**31** - `SALA,`__
**32** - `SOBRADO,`__
**33** - `SOBRELOJA,`__
**34** - `SUBSOLO,`__
**35** - `TEATRO,`__
**36** - `TELHEIRO,`__
**37** - `TERREO,`__
**38** - `UI,`__
**39** - `UNID_C,`__
**40** - `VILA;`__

#### `Bairro`:

**0** - `BAIRRO_INEXISTENTE,`__
**1** - `CENTRO,`__
**2** - `SANTO_ANTONIO_DO_POTENGI,`__
**3** - `REGOMOLEIRO,`__
**4** - `NOVO_AMARANTE,`__
**5** - `JARDIM_LOLA,`__
**6** - `GOLANDIM,`__
**7** - `MILHARADA,`__
**8** - `LOTEAMENTO_NEBRASKA,`__
**9** - `LOTEAMENTO_SANTA_LUZIA,`__
**10** - `LOTEAMENTO_PARQUE_DAS_CERAMICAS,`__
**11** - `LOTEAMENTO_ALMEIDAO,`__
**12** - `LOTEAMENTO_SAMBURA,`__
**13** - `LOTEAMENTO_SAMBURA_II,`__
**14** - `LOTEAMENTO_CANAA,`__
**15** - `LOTEAMENTO_PARQUE_DOS_SONHOS_AMARANTE,`__
**16** - `CONJUNTO_MONTE_LIBANO_NOVO_AMARANTE,`__
**17** - `LOTEAMENTO_SOL_NASCENTE_REGOMOLEIRO,`__
**18** - `LOTEAMENTO_SAO_FRANCISCO,`__
**19** - `LOTEAMENTO_PARQUE_DOS_EUCALIPTOS_AMARANTE,`__
**20** - `CONJUNTO_RESIDENCIAL_PARQUE_DOS_COQUEIROS,`__
**21** - `LOTEAMENTO_JARDIM_LEBLOM_GOLANDIM,`__
**22** - `LOTEAMENTO_GIZELDA_CAMARA_NOVO_AMARANTE,`__
**23** - `LOTEAMENTO_BELA_VISTA_AMARANTE,`__
**24** - `LOTEAMENTO_PATAMAR_I_JARDIM_LOLA,`__
**25** - `LOTEAMENTO_PATAMAR_II_JARDIM_LOLA,`__
**26** - `LOTEAMENTO_VEGA_JARDIM_LOLA,`__
**27** - `CONJUNTO_PROLAR_AMARANTE,`__
**28** - `CONJUNTO_ALAMEDA_POTIGUAR_AMARANTE,`__
**29** - `LOTEAMENTO_SAO_DOMINGOS_REGOMOLEIRO,`__
**30** - `LOTEAMENTO_SAO_FRANCISCO_I_REGOMOL,`__
**31** - `LOTEAMENTO_CAPINHACU_MASSARANDUB,`__
**32** - `CONJUNTO_RESIDENCIAL_MORADA_ESPACO_ABERTO,`__
**33** - `LOTEAMENTO_LISBOA_SANTO_ANT_POTENGI_,`__
**34** - `LOTEAMENTO_PARQUE_IGARACU_GUAJIRU,`__
**35** - `SANTO_ANTONIO,`__
**36** - `LOTEAMENTO_ESPLANADA_I_SANTO_ANTONIO,`__
**37** - `LOTEAMENTO_REGOMOLEIRO,`__
**38** - `LOTEAMENTO_ESPLANADA_II_SANTO_ANTONIO,`__
**39** - `LOTEAMENTO_PARQUE_MONTE_LIBANO_REGOMOLEIRO,`__
**40** - `LOTEAMENTO_VILA_SAO_JORGE_GUAJIRU,`__
**41** - `LOTEAMENTO_JARDIM_REDENCAO_GUAJI,`__
**42** - `LOTEAMENTO_NOVO_JARDIM_REDENCAO_I,`__
**43** - `LOTEAMENTO_NOVO_JARDIM_REDENCAO_II,`__
**44** - `LOTEAMENTO_NOVA_ZELANDIA_OLHO_D,`__
**45** - `LOTEAMENTO_PARQUE_INDUSTRIAL_OLHO_D,`__
**46** - `LOTEAMENTO_CAMPO_BELO_OLHO_D,`__
**47** - `LOTEAMENTO_BOA_VISTA_I_JARDINS,`__
**48** - `LOTEAMENTO_BOA_VISTA_II_JARDINS,`__
**49** - `LOTEAMENTO_BOA_VISTA_III_JARDINS,`__
**50** - `LOTEAMENTO_JARDIM_JARDINS,`__
**51** - `LOTEAMENTO_JARDIM_BRASIL_JARDINS,`__
**52** - `LOTEAMENTO_JARDIM_FRANCESA_GUAJI,`__
**53** - `LOTEAMENTO_SAO_PEDRO_AMARANTE,`__
**54** - `LOTEAMENTO_SAO_PEDRO_SANTO_ANT_POTENGI_,`__
**55** - `LOTEAMENTO_MANOEL_BEZERRA_AMARANTE,`__
**56** - `LOTEAMENTO_VILA_PARAISO_OLHO_D,`__
**57** - `LOTEAMENTO_JOAO_ANGELO_DA_FONSECA,`__
**58** - `LOTEAMENTO_MONTE_LIBANO_AMARANTE,`__
**59** - `LOTEAMENTO_MONTE_LIBANO_II_NOVO_AMARA,`__
**60** - `CONJUNTO_REGOMOLEIRO_III,`__
**61** - `LOTEAMENTO_PADRE_JOAO_MARIA,`__
**62** - `LOTEAMENTO_SAO_FRANCISCO_III_GOLANDIM,`__
**63** - `LOTEAMENTO_NOVO_SAO_GONCALO,`__
**64** - `LOTEAMENTO_ALTO_DE_SAO_GONCALO,`__
**65** - `LOTEAMENTO_ALTO_DAS_COLINAS,`__
**66** - `LOTEAMENTO_SANTA_TEREZINHA_I,`__
**67** - `LOTEAMENTO_SANTA_TEREZINHA_II,`__
**68** - `LOTEAMENTO_SANTA_TEREZINHA_III,`__
**69** - `LOTEAMENTO_NOVA_ALVORADA,`__
**70** - `LOTEAMENTO_RECANTO,`__
**71** - `LOTEAMENTO_REGOMOLEIRO_I,`__
**72** - `LOTEAMENTO_REGOMOLEIRO_II,`__
**73** - `NOVA_ZELANDIA_II_OLHO_D,`__
**74** - `LOTEAMENTO_GANCHO_AMARANTE,`__
**75** - `LOTEAMENTO_PLANALTO,`__
**76** - `LOTEAMENTO_TEREZA_G_DA_SILVA_AMARANTE,`__
**77** - `LOTEAMENTO_NOVO_MILENIO_TRIGUEIROS_,`__
**78** - `LOTEAMENTO_HORIZONTE_REGOMOLEIRO_,`__
**79** - `LOTEAMENTO_SAO_CARLOS,`__
**80** - `LOTEAMENTO_PARQUE_DAS_ROSAS,`__
**81** - `LOTEAMENTO_ENCANTO,`__
**82** - `BARREIROS,`__
**83** - `OLHO_DAGUA_DO_CARRILHO,`__
**84** - `MORADA_ESPACO_ABERTO,`__
**85** - `LOTEAMENTO_JARDIM_BELO_HORIZONTE,`__
**86** - `MACARANDUBA,`__
**87** - `DT_INDUSTRIAL,`__
**88** - `PASSAGEM_DA_VILA,`__
**89** - `AMARANTE,`__
**90** - `CONJUNTO_JARDIM_PETROPOLIS,`__
**91** - `CONJUNTO_IPE_AMARANTE,`__
**92** - `LAGOA_AZUL,`__
**93** - `GUANDUBA,`__
**94** - `LOTEAMENTO_NOVA_MARBELLA_REGOMOLEIRO,`__
**95** - `ZONA_RURAL,`__
**96** - `ZONA_DE_EXPANSAO_URBANA,`__
**97** - `OITEIROS,`__
**98** - `GUAJIRU,`__
**99** - `URUACU,`__
**100** - `COQUEIROS,`__
**101** - `IGREJA_NOVA,`__
**102** - `SERRINHA,`__
**103** - `CARNAUBINHA,`__
**104** - `BELA_VISTA,`__
**105** - `CHA_DO_MORENO,`__
**106** - `LADEIRA_GRANDE,`__
**107** - `JACOBINA,`__
**108** - `POCO_DE_PEDRA,`__
**109** - `JACARE_MIRIM,`__
**110** - `PAJUCARA,`__
**111** - `CAMPOS_VERDES_BOULEVARD,`__
**112** - `OLHO_DAGUA_DO_CHAPEU,`__
**113** - `LOTEAMENTO_CIDADE_DAS_FLORES,`__
**114** - `BARRO_DURO,`__
**115** - `LOTEAMENTO_PLAZA_GARDENS,`__
**116** - `OLHO_DAGUA_DE_BAIXO,`__
**117** - `CIDADE_DO_SOL,`__
**118** - `TRIGUEIROS,`__
**119** - `LOTEAMENTO_CIDADE_DAS_ROSAS,`__
**120** - `IGAPO,`__
**121** - `FELIPE_CAMARAO,`__
**122** - `PAU_FERRO,`__
**123** - `UTINGA,`__
**124** - `DESM_BOSQUE_DOS_COQUEIROS,`__
**125** - `JARDIM_PETROPOLIS,`__
**126** - `JARDINS,`__
**127** - `JACAREPAGUA,`__
**128** - `CALIFORNIA,`__
**129** - `CATAMBOEIRA,`__
**130** - `JARDIM_ARVOREDO,`__
**131** - `OLHO_DAGUA,`__
**132** - `RIACHO_DO_MEIO,`__
**133** - `NOVO_SAO_GONCALO,`__
**134** - `JENIPAPU,`__
**135** - `SANTA_TEREZINHA,`__
**136** - `RIO_DA_PRATA,`__
**137** - `OUTROS,`__
**138** - `SANTOS_DUMONT,`__
**139** - `DESM_LISBOA_SANTO_ANTONIO;`__

#### `Edifício`:

**0** - `CONJUNTO_REGOMOLEIRO_III,`__
**1** - `CONJUNTO_JARD_PETROPOLIS,`__
**2** - `CONDOMINIO_BRISA_POTENGI_I,`__
**3** - `CONDOMINIO_BRISA_POTENGI_II,`__
**4** - `CONDOMINIO_PORTO_DO_POTENGI,`__
**5** - `CONDOMINIO_CORAIS_DO_POTENGI_I,`__
**6** - `CONDOMINIO_GAMBOA_POTENGI_I,`__
**7** - `CONDOMINIO_GAMBOA_POTENGI_II,`__
**8** - `CONDOMINIO_GAMBOA_POTENGI_III,`__
**9** - `CONDOMINIO_GAMBOA_POTENGI_IV,`__
**10** - `CONDOMINIO_CORAIS_DO_POTENGI_II,`__
**11** - `CONDOMINIO_CORAIS_DO_POTENGI_III,`__
**12** - `CONDOMINIO_CORAIS_DO_POTENGI_IV,`__
**13** - `CONDOMINIO_CORAIS_DO_POTENGI_V,`__
**14** - `CONJUNTO_AIRTON_SENNA,`__
**15** - `CONDOMINIO_VILA_PARAISO,`__
**16** - `CONDOMINIO_BELEM,`__
**17** - `ARTE_OPERA_I,`__
**18** - `ARTE_OPERA_II,`__
**19** - `RESIDENCIAL_AMAZONAS,`__
**20** - `RESIDENCIAL_VILA_FLOR,`__
**21** - `PARQUE_DOS_GIRASSOIS,`__
**22** - `MANARI,`__
**23** - `CONDOMINIO_RECANTO_DAS_ARVORESIDENCIAL_I,`__
**24** - `CONDOMINIO_MIRANTES_DA_LAGOA_1,`__
**25** - `RESIDENCIAL_GERBERA,`__
**26** - `JARDIM_DOS_LIRIOS,`__
**27** - `JARDIM_DAS_HORTENCIAS,`__
**28** - `CONDOMINIO_PORTO_DO_POTENGI_II,`__
**29** - `CONDOMINIO_PORTO_DO_POTENGI_III,`__
**30** - `CONDOMINIO_PORTO_DO_POTENGI_IV,`__
**31** - `CONDOMINIO_PORTO_DO_POTENGI_V,`__
**32** - `CONDOMINIO_PORTO_DO_POTENGI_VI,`__
**33** - `RESIDENCIAL_INTERCITIES,`__
**34** - `CONDOMINIO_CORAIS_DO_POTENGI_VI,`__
**35** - `CONDOMINIO_CORAIS_DO_POTENGI_VII,`__
**36** - `CONDOMINIO_CORAIS_DO_POTENGI_VIII,`__
**37** - `CONDOMINIO_CORAIS_DO_POTENGI_10,`__
**38** - `CONDOMINIO_CORAIS_DO_POTENGI_11,`__
**39** - `CONDOMINIO_RESIDENCIAL_VILLAGE,`__
**40** - `CONDOMINIO_LUANA_AVILA,`__
**41** - `ESCOLA_LEA_FELIPE,`__
**42** - `CONDOMINIO_RESIDENCIAL_SAO_GONCALO,`__
**43** - `SHOCK_SHOW,`__
**44** - `CONDOMINIO_ALHAMBRA_I,`__
**45** - `CONDOMINIO_RESIDENCIAL_PORTO_UNICO,`__
**46** - `CONDOMINIO_RESIDENCIAL_CIDADE_DO_CABO,`__
**47** - `RESIDENCIAL_CANTO_DOS_PASSAROS,`__
**48** - `RESIDENCIAL_JEQUITIBA,`__
**49** - `RAIZEN_COMBUSTIVEIS_S_A_,`__
**50** - `CONDOMINIO_SAO_GONCALO_AMARANTE_01,`__
**51** - `RESIDENCIAL_IPE_AMARELO,`__
**52** - `CONDOMINIO_SAO_GONCALO_AMARANTE_02,`__
**53** - `RESIDENCIAL_JACARANDA,`__
**54** - `CONDOMINIO_SAO_GONCALO_AMARANTE_03,`__
**55** - `CONDOMINIO_SAO_GONCALO_AMARANTE_04,`__
**56** - `RESIDENCIAL_PIRANGI,`__
**57** - `CONDOMINIO_SAO_GONCALO_AMARANTE_05,`__
**58** - `RESIDENCIAL_TIBAU_DO_SUL,`__
**59** - `CONDOMINIO_SAO_GONCALO_AMARANTE_06,`__
**60** - `CONJUNTO_IPE_GANCHO,`__
**61** - `RESIDENCIAL_ARAUCARIA,`__
**62** - `RESIDENCIAL_FLAMBOYANT,`__
**63** - `AREA_REM_CID_DOS_PINTORESIDENCIAL_I_A,`__
**64** - `AREA_REM_CID_DOS_PINTORESIDENCIAL_I_B,`__
**65** - `AREA_REM_CID_DOS_PINTORESIDENCIAL_I_C,`__
**66** - `AREA_REM_CID_DOS_PINTORESIDENCIAL_III,`__
**67** - `QUINTA_DO_GUAJIRU_I,`__
**68** - `QUINTA_DO_GUARIJU_II,`__
**69** - `QUINTA_DO_GUARIJU_III,`__
**70** - `QUINTA_DO_GUARIJU_IV,`__
**71** - `QUINTA_DO_GUARIJU_V,`__
**72** - `QUINTA_DO_GUARIJU_VI,`__
**73** - `QUINTA_DO_GUARIJU_VII,`__
**74** - `QUINTA_DO_GUARIJU_VIII,`__
**75** - `IPES_I,`__
**76** - `IPES_II,`__
**77** - `IPES_III,`__
**78** - `IPES_IV,`__
**79** - `IPES_V,`__
**80** - `IPES_VI,`__
**81** - `IPES_VII,`__
**82** - `IPES_VIII,`__
**83** - `IPES_IX,`__
**84** - `PROSPERAR_RESIDENCE_I,`__
**85** - `PROSPERAR_RESIDENCE_II,`__
**86** - `PROSPERAR_RESIDENCE_III,`__
**87** - `PROSPERAR_RESIDENCE_IV,`__
**88** - `PROSPERAR_RESIDENCE_V,`__
**89** - `RESIDENCIAL_LUXEMBURGO,`__
**90** - `RESIDENCIAL_LARANJEIRAS,`__
**91** - `RESIDENCIAL_GARDENIA,`__
**92** - `BOSQUE_RESIDENCIAL,`__
**93** - `CONFORT_COLISEUM,`__
**94** - `RESIDENCIAL_OLHO_DAGUA_I,`__
**95** - `PORTO_ESPERANCA,`__
**96** - `RESIDENCIAL_DAS_ALAMANDAS,`__
**97** - `RESIDENCIAL_PORTO_UNICO,`__
**98** - `RESIDENCIAL_BARCELONA,`__
**99** - `CONDOMINIO_ESPERANCA_I,`__
**100** - `CONDOMINIO_ACACIAS,`__
**101** - `CONDOMINIO_PORTAL_DAS_FLORES,`__
**102** - `RESIDENCIAL_SAO_GONCALO,`__
**103** - `CONDOMINIO_PARQUE_DAS_FLORES,`__
**104** - `CONDOMINIO_ALAMO,`__
**105** - `CONDOMINIO_BOSQUE_DOS_BURITIS,`__
**106** - `RESIDENCIAL_BARRA_DE_CUNHAU,`__
**107** - `MIRANTES_DA_LAGOA_II,`__
**108** - `RESIDENCIAL_ALTO_DOS_LIRIOS_II,`__
**109** - `RESIDENCIAL_ALTO_DOS_LIRIOS_V,`__
**110** - `RESIDENCIAL_ALTO_DOS_LIRIOS_III,`__
**111** - `RESIDENCIAL_DAS_ORQUIDEAS,`__
**112** - `RESIDENCIAL_ALTO_DOS_LIRIOS_IV,`__
**113** - `RESIDENCIAL_MURIU,`__
**114** - `RESIDENCIAL_GALINHOS,`__
**115** - `RESIDENCIAL_PRAIA_DE_JACUMA,`__
**116** - `RESIDENCIAL_DAS_BROMELIAS_I,`__
**117** - `RESIDENCIAL_DAS_BROMELIAS_II,`__
**118** - `RESIDENCIAL_DAS_BROMELIAS_III,`__
**119** - `CONDOMINIO_RESIDENCIAL_CASA_NOVA_GREEN,`__
**120** - `RESIDENCIAL_RECANTO_DAS_BROMELIAS_III;`__

### `Informações da Unidade`:
#### `Limitação`:

**0** - `MURADO,`__
**1** - `PARCIALMENTE_MURADO,`__
**2** - `NAO_MURADO;`__

#### `Patrimônio`:

**0** - `PARTICULAR,`__
**1** - `PUBLICO,`__
**2** - `RELIGIOSO,`__
**3** - `OUTROS;`__

### `Informações da edificação`:
#### `Tipo de imóvel`:

**0** - `APARTAMENTO,`__
**1** - `EDIFICIO_COMERCIAL,`__
**2** - `CASA_ISOLADA,`__
**3** - `CASA_GERMINADA_1L,`__
**4** - `CASA_GERMINADA_2L,`__
**5** - `LOJA_GALERIA_SHOPPING,`__
**6** - `CLUBE_CINEMA,`__
**7** - `GINASIO,`__
**8** - `EDIFICACAO_ESPECIAL,`__
**9** - `EDUCACAO,`__
**10** - `TEMPLO,`__
**11** - `GARAGEM_DEPOSITO,`__
**12** - `HOTEL_POUSADA_MOTEL,`__
**13** - `GALPAO,`__
**14** - `INDUSTRIA_FABRICA,`__
**15** - `HOSPITAL_CLINICA,`__
**16** - `SUBSTACAO,`__
**17** - `POSTO_DE_COMBUSTIVEL,`__
**18** - `INSTITUICAO_FINANCEIRA,`__
**19** - `TELHEIRO_EDIFICACAO_PRECARIA,`__
**20** - `CONTRUCAO_PRECARIA,`__
**21** - `TERRENO;`__

#### `Tipo de Estrutura`:

**0**	-	`CONCRETO,`__
**1**	-	`MISTA,`__
**2**	-	`METALICA,`__
**3**	-	`ALVENARIA,`__
**4**	-	`MADEIRA,`__
**5**	-	`TAIPA,`__
**6**	-	`OUTROS;`__

#### `Utilização do imóvel`:

**0** - `RESIDENCIAL,`__
**1** - `INDUSTRIAL,`__
**2** - `MISTA,`__
**3** - `COMERCIAL,`__
**4** - `HOSPITAL,`__
**5** - `ENTRADA_PUBLICA,`__
**6** - `PRESTACAO_DE_SERVICO,`__
**7** - `EDUCACAO;`__

#### `Padrão de Qualidade`:

**0** - `ESPECIAL,`__
**1** - `OTIMO,`__
**2** - `BOM,`__
**3** - `REGULAR;`__

### `Informações do terreno`:
#### `Pedologia`:

**0**	-	`NORMAL,`__
**1**	-	`ALAGADO_TOTAL,`__
**2**	-	`ALAGADO_50_POSITIVO,`__
**3**	-	`ALAGADO_50_NEGATIVO;`__

#### `Topografia`:

**0**	-	`PLANO,`__
**1**	-	`ACLIVE_DECLIVE,`__
**2**	-	`REDUCAO_DE_CAPACIDADE,`__
**3**	-	`FORMATO_QUE_IMPEDE_CONSTRUCAO;`__

#### `Estado de Conservação`:

**0**	-	`OTIMO,`__
**1**	-	`BOM,`__
**2**	-	`REGULAR,`__
**3**	-	`RUIM;`__

#### `Situação do Terreno`:

**0**	-	`MEIO_DE_QUADRA,`__
**1**	-	`ENCRAVADO,`__
**2**	-	`ESQUINA,`__
**3**	-	`MAIS_DE_UMA_FRENTE,`__
