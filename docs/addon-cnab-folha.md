# CNAB Folha

<div class="confluence-card" markdown="1">

<details class="custom-expand" open markdown="1">
<summary>
  <span class="summary-title"><span class="summary-number">01.</span> Visão Geral</span>
</summary>
<div class="content-body" markdown="1">

### 1. Visão Geral

Este produto tem por objetivo otimizar o processo de pagamento de Funcionários.

**Principais vantagens do produto:**

- Automatização do processo de pagamento de líquidos da Folha com transferência de arquivos CNAB junto ao Banco (remessa).

Este manual tem como objetivo auxiliar na utilização das novas funcionalidades disponibilizadas pelo Pacote.

</div>
</details>

<details class="custom-expand" markdown="1">
<summary>
  <span class="summary-title"><span class="summary-number">02.</span> Bancos Contemplados</span>
</summary>
<div class="content-body" markdown="1">

### 2. Bancos Contemplados

<table class="banks-table">
  <thead>
    <tr>
      <th>Banco</th>
      <th>Modelo</th>
      <th>Segmentos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>BRADESCO (237)</strong></td>
      <td>500 posições (PAG-FOR)<br>240 posições (FEBRABAN)</td>
      <td><strong>Segmento A</strong><br>- Crédito em Conta Corrente<br>- Crédito em Conta Poupança<br>- Ordem de Pagamento, sem aviso ao favorecido.<br><strong>Segmento B</strong><br>- DOC<br>- TED</td>
    </tr>
    <tr>
      <td><strong>ITAÚ (341) SISPAG</strong></td>
      <td>240 posições (SISPAG)<br>240 posições (FEBRABAN)</td>
      <td><strong>Segmento A</strong><br>- Crédito em Conta Corrente<br>- Crédito em Conta Poupança<br>- Ordem de Pagamento, sem aviso ao favorecido.<br><strong>Segmento B</strong><br>- DOC<br>- TED</td>
    </tr>
     <tr>
      <td><strong>CAIXA (104)</strong></td>
      <td>240 posições (SIACC)</td>
      <td><strong>Segmento A</strong><br>- Crédito em Conta Corrente<br>- Crédito em Conta Poupança<br>- Ordem de Pagamento, sem aviso ao favorecido.<br><strong>Segmento B</strong><br>- DOC<br>- TED</td>
    </tr>
     <tr>
      <td><strong>B.BRASIL (001)</strong></td>
      <td>240 posições (FEBRABAN)</td>
      <td><strong>Segmento A</strong><br>- Crédito em Conta Corrente<br>- Crédito em Conta Poupança<br>- Ordem de Pagamento, sem aviso ao favorecido.<br><strong>Segmento B</strong><br>- DOC<br>- TED</td>
    </tr>
     <tr>
      <td><strong>SICREDI (748)</strong></td>
      <td>240 posições (FEBRABAN)</td>
      <td><strong>Segmento A</strong><br>- Crédito em Conta Corrente<br>- Crédito em Conta Poupança<br>- Ordem de Pagamento, sem aviso ao favorecido.<br><strong>Segmento B</strong><br>- DOC<br>- TED</td>
    </tr>
  </tbody>
</table>
</div>
</details>

<details class="custom-expand" markdown="1">
<summary markdown="1">
  <span class="summary-title"><span class="summary-number">03.</span> Fluxo Operacional</span>
</summary>
<div class="content-body" markdown="1">

### 3. Fluxo Operacional

![Fluxo Operacional](assets/Fluxograma.png){.flow-image}

</div>
</details>

<details class="custom-expand" markdown="1">
<summary markdown="1">
  <span class="summary-title"><span class="summary-number">04.</span> Rotinas do Pacote</span>
</summary>
<div class="content-body" markdown="1">

### 4. Rotinas do Pacote

<table class="banks-table">
  <thead>
    <tr>
      <th>Função</th>
      <th>Descriçãp</th>
      <th>Chamada</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>P003C01</strong></td>
      <td>Rotina centralizadora para implementação de Pontos de Entrada para integração do módulo x pacote.</td>
      <td>---</td>
    </tr>
    <tr>
      <td><strong>X003C01</strong></td>
      <td>Rotina centralizadora de funções genéricas do pacote.</td>
      <td>---</td>
    </tr>
     <tr>
      <td><strong>UPD003C</strong></td>
      <td> Programa compatibilizador do Dicionário de Dados para aplicação do pacote.</td>
      <td>---</td>
    </tr>
  </tbody>
</table>
</div>
</details>

<details class="custom-expand" markdown="1">
<summary markdown="1">
  <span class="summary-title"><span class="summary-number">05.</span> Parâmetros</span>
</summary>
<div class="content-body" markdown="1">

### 5. Parâmetros

<table class="banks-table">
  <thead>
    <tr>
      <th>Nome</th>
      <th>Tipo</th>
      <th>Descrição</th>
      <th>Conteúdo</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>P003C01</strong></td>
      <td>Lógico</td>
      <td>Ativa utilizacao do ADD-ON CNAB Folha Pagto</td>
      <td>.T.</td>
    </tr>
  </tbody>
</table>
</div>
</details>

<details class="custom-expand" markdown="1">
<summary markdown="1">
  <span class="summary-title"><span class="summary-number">06.</span> Pontos de Entrada Padrão X Compatibilização ADD-ON</span>
</summary>
<div class="content-body" markdown="1">

### 6. Pontos de Entrada Padrão

<table class="banks-table">
  <thead>
    <tr>
      <th>Nome</th>      
      <th>Descrição</th>
      <th>Implementação</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>GP410ARQ</strong></td>
      <td>Ponto de Entrada na geração <strong>CNAB</strong> de Líquidos de funcionários executado antes de iniciar o processamento.</td>
      <td markdown="1">
```advpl
// Chamada específica para uso do ADD-ON de CNAB FOLHA DE PAGAMENTO 
If ExistBlock("P003C01")
    U_P003C01("GP410ARQ")
EndIf
```
</td>
    </tr>
    <tr>
      <td><strong>GP410DES</strong></td>
      <td>Ponto de Entrada na geração <strong>CNAB</strong> de Líquidos de funcionários executado no processamento de cada registro/movimento para efetuar filtro.</td>
      <td markdown="1">
```advpl
// Chamada específica para uso do ADD-ON de CNAB FOLHA DE PAGAMENTO
If ExistBlock("P003C01")
    lRet := U_P003C01("GP410DES")
EndIf
```
</td>
    </tr>
    <tr>
      <td><strong>GP450ARQ</strong></td>
      <td>Ponto de Entrada na geração <strong>SISPAG</strong> de Líquidos de funcionários executado antes de iniciar o processamento.</td>
      <td markdown="1">
```advpl
//  Chamada específica para uso do ADD-ON de CNAB FOLHA DE PAGAMENTO
If ExistBlock("P003C01")
    U_P003C01("GP450ARQ")
EndIf
```
</td>
    </tr>
    <tr>
      <td><strong>GP450DES</strong></td>
      <td>Ponto de Entrada na geração <strong>SISPAG</strong> de Líquidos de funcionários executado no processamento de cada registro/movimento para efetuar filtro.</td>
      <td markdown="1">
```advpl
//  Chamada específica para uso do ADD-ON de CNAB FOLHA DE PAGAMENTO
If ExistBlock("P003C01")
    lRet := U_P003C01("GP450DES")
EndIf
```
</td>
    </tr>
  </tbody>
</table>
</div>
</details>

<details class="custom-expand" markdown="1">
<summary markdown="1">
  <span class="summary-title"><span class="summary-number">07.</span> Pontos de entrada específicos ADDON</span>
</summary>
<div class="content-body" markdown="1">

### 7. Pontos de entrada específicos ADDON

<strong>Não há pontos de entrada específicos para este ADDON</strong>

</div>
</details>

<details class="custom-expand" markdown="1">
<summary markdown="1">
  <span class="summary-title"><span class="summary-number">08.</span> Campos Personalizados (SEE - Parâmetros de Banco)</span>
</summary>
<div class="content-body" markdown="1">

### 8. (SEE - Parâmetros de Banco)

<strong>Não há parâmetros de banco específicos para este ADDON</strong>

</div>
</details>

<details class="custom-expand" markdown="1">
<summary markdown="1">
  <span class="summary-title"><span class="summary-number">09.</span> Campos Padrões</span>
</summary>
<div class="content-body" markdown="1">

### 9. Campos Padrões (SEE - Parâmetros de Banco)

<table class="banks-table">
  <thead>
    <tr>
      <th>Campo</th>
      <th>Titulo de</th>
      <th>Titulo para</th>
      <th>Descrição de</th>
      <th>Descrição para</th>
      <th>Help de</th>
      <th>Help para</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>EE_FORMEN1</strong></td>
      <td>---</td>
      <td>---</td>
      <td>---</td>
      <td>---</td>
      <td>---</td>
      <td>---</td>
    </tr>
    <tr>
      <td><strong>EE_FORMEN2</strong></td>
      <td>---</td>
      <td>---</td>
      <td>---</td>
      <td>---</td>
      <td>---</td>
      <td>---</td>
    </tr>
  </tbody>
</table>
</div>
</details>

<details class="custom-expand" markdown="1">
<summary markdown="1">
  <span class="summary-title"><span class="summary-number">10.</span> Campos personalizados (SA2 - Cadastro de Fornecedores)</span>
</summary>

<div class="content-body" markdown="1">  

### 10. Campos personalizados (SA2 - Cadastro de Fornecedores)

<details class="field-expand" markdown="1">
<summary markdown="1">
<span class="summary-title-sub"><span class="summary-number" style="color: #FF6000;">Campo</span> **RA_X_DVCTA**</span>
</summary>

<div class="content-body" markdown="1">

<table class="banks-table">
  <tbody>
    <tr>
      <th>Tipo</th><td>Caracter</td>
      <th>Tamanho</th><td>2</td>
      <th>Decimal</th><td>0</td>
      <th>Formato</th><td>@!</td>
    </tr>
    <tr>
      <th>Contexto</th><td>Real</td>
      <th>Propriedade</th><td>Alterar</td>
      <th>Obrigatório</th><td>N</td>
      <th>Browse</th><td>N</td>
    </tr>
    <tr>
      <th>Título</th><td colspan="7">DV Conta</td>
    </tr>
    <tr>
      <th>Descrição</th><td colspan="7">Digito Verificador Conta</td>
    </tr>
  </tbody>
</table>

#### <strong>Help</strong>
<div class="help-box" markdown="1">
Digito Verificador da Conta para pagamento de Salario do Funcionario.
</div>

#### <strong>Configurações adicionais</strong>
<table class="banks-table">
  <tbody>
    <tr><th>F3</th><td>---</td></tr>
    <tr><th>Modo Edição</th><td>---</td></tr>
    <tr><th>Val. Usuário</th><td>---</td></tr>
    <tr><th>Lista Opções</th><td>---</td></tr>
    <tr><th>Inicializador</th><td>---</td></tr>
    <tr><th>Ini. Browse</th><td>---</td></tr>
  </tbody>
</table>
</div>
</details>

<details class="field-expand" markdown="1">
<summary markdown="1">
<span class="summary-title-sub"><span class="summary-number" style="color: #FF6000;">Campo</span> **RA_X_FLCTO**</span>
</summary>

<div class="content-body" markdown="1">

<table class="banks-table">
  <tbody>
    <tr>
      <th>Tipo</th><td>Caracter</td>
      <th>Tamanho</th><td>1</td>
      <th>Decimal</th><td>0</td>
      <th>Formato</th><td>@!</td>
    </tr>
    <tr>
      <th>Contexto</th><td>Real</td>
      <th>Propriedade</th><td>Alterar</td>
      <th>Obrigatório</th><td>N</td>
      <th>Browse</th><td>N</td>
    </tr>
    <tr>
      <th>Título</th><td colspan="7">Forma Pagto</td>
    </tr>
    <tr>
      <th>Descrição</th><td colspan="7">Forma de Pagamento CNAB</td>
    </tr>
  </tbody>
</table>

#### <strong>Help</strong>
<div class="help-box" markdown="1">
Forma de pagamento de Salario via CNAB / SISPAG para filtro na geracao do arquivo.
</div>

#### <strong>Configurações adicionais</strong>  
<table class="banks-table">
  <tbody>
    <tr><th>F3</th><td>---</td></tr>
    <tr><th>Modo Edição</th><td>---</td></tr>
    <tr><th>Val. Usuário</th><td>---</td></tr>
    <tr><th>Lista Opções</th><td>1=Deposito Conta;2=Ordem Pagamento;3=Cartao Salario;</td></tr>
    <tr><th>Inicializador</th><td>---</td></tr>
    <tr><th>Ini. Browse</th><td>---</td></tr>
  </tbody>
</table>
</div>
</details>

<details class="field-expand" markdown="1">
<summary markdown="1">
<span class="summary-title-sub"><span class="summary-number" style="color: #FF6000;">Campo</span> **RA_X_DVAGE**</span>
</summary>

<div class="content-body" markdown="1">

<table class="banks-table">
  <tbody>
    <tr>
      <th>Tipo</th><td>Caracter</td>
      <th>Tamanho</th><td>1</td>
      <th>Decimal</th><td>0</td>
      <th>Formato</th><td>@!</td>
    </tr>
    <tr>
      <th>Contexto</th><td>Real</td>
      <th>Propriedade</th><td>Alterar</td>
      <th>Obrigatório</th><td>N</td>
      <th>Browse</th><td>N</td>
    </tr>
    <tr>
      <th>Título</th><td colspan="7">DV Agencia</td>
    </tr>
    <tr>
      <th>Descrição</th><td colspan="7">	Digito Verificador Agencia</td>
    </tr>
  </tbody>
</table>

#### <strong>Help</strong>
<div class="help-box" markdown="1">
Digito Verificador da Agencia para pagamento de Salario do Funcionario.
</div>

#### <strong>Configurações adicionais</strong>  
<table class="banks-table">
  <tbody>
    <tr><th>F3</th><td>---</td></tr>
    <tr><th>Modo Edição</th><td>---</td></tr>
    <tr><th>Val. Usuário</th><td>---</td></tr>
    <tr><th>Lista Opções</th><td>---</td></tr>
    <tr><th>Inicializador</th><td>---</td></tr>
    <tr><th>Ini. Browse</th><td>---</td></tr>
  </tbody>
</table>
</div>
</details>

</div>
</details>

<details class="custom-expand" markdown="1">
<summary markdown="1">
  <span class="summary-title"><span class="summary-number">11.</span> Campos Padrões (SE1 - Contas a Receber)</span>
</summary>
<div class="content-body" markdown="1">

### 11. Campos Padrões (SE1 - Contas a Receber)

<strong>Não há campos da SE1 para este ADDON</strong>

</div>
</details>

<details class="custom-expand" markdown="1">
<summary markdown="1">
  <span class="summary-title"><span class="summary-number">12.</span> Manual de Operação</span>
</summary>
<div class="content-body" markdown="1">

### 12. Manual de Operação

<div class="content-body" markdown="1">

#### 1. Cadastros

##### 1.1 PARAMETROS PARA CNAB/SISPAG

<strong>Módulo</strong> Gestão de Pessoal

Atualizações -> Definições de Cálculo -> Manutenção de Tabelas

Localizar e Alterar a tabela <strong>S052</strong> - Parâmetros para CNAB/SISPAG

Neste cadastro são definidas as contas de cada banco da Empresa para débito dos pagamentos, assim como outras informações necessárias para a geração dos arquivos de remessa dos bancos. Lembrando que os bancos devem estar previamente cadastrados no módulo Financeiro.

Exemplo de tela (dados fictícios):

![](assets/soffice.bin_7HBt6t3HFk.jpg){.flow-image}

Seu correto preenchimento é de suma importância, abaixo os principais campos que devem ser observados:

* <strong style="color: #FF6000;">Filial</strong>: A parametrização pode ser diferenciada entre filiais se houver necessidade, caso contrário deverá manter o campo Filial em branco para que a tabela seja comum a todas as filiais.
* <strong style="color: #FF6000;">Mês/Ano</strong>: Deixar em branco.
* <strong style="color: #FF6000;">Sequencia</strong>: Automático
* <strong style="color: #FF6000;">Código do Convênio</strong>: informar o número do convênio da sua Empresa junto ao banco correspondente ao código do contrato do serviço de pagamento, fornecido pelo banco.
* <strong style="color: #FF6000;">Banco, Agência, DV Agência, Conta Débito, DV Conta</strong>: informe ou selecione via F3 as contas bancárias para débito do pagamento de salários (tabela SA6).
* <strong style="color: #FF6000;">Sequencial Arquivo</strong>: identificador único de cada arquivo remessa gerado, por banco. Deixar em branco se for a primeira geração onde o sistema vai numerar automaticamente a cada geração do arquivo; caso contrário, informe o último sequencial já gerado.

##### 1.2 CADASTRO DE FUNCIONARIOS
<strong>Módulo:</strong> Gestão de Pessoal

Atualizações -> Funcionário -> Funcionários.

No cadastro de funcionários, atentar para o preenchimento correto dos campos abaixo para utilização na geração do arquivo remessa:

![](assets/soffice.bin_YbcJ0QC9OS.jpg){.flow-image}

Seu correto preenchimento é de suma importância, abaixo os principais campos que devem ser observados para geração do CNAB:

* <strong style="color: #FF6000;">Bco.Ag.D.Sal</strong>: informe o código do Banco e Agência para depósito do salário. Funcionários sem banco/agência/conta não serão gerados no arquivo CNAB/SISPAG.
* <strong style="color: #FF6000;">Dig. Agência</strong>: Dígito verificador da agência, deve ficar separado do campo acima.
* <strong style="color: #FF6000;">Sequencia</strong>: Dígito verificador da agência, deve ficar separado do campo acima.
* <strong style="color: #FF6000;">Tipo.Cta.Sal</strong>:  informe o tipo da conta para depósito do salário, este campo será utilizado para filtro do funcionário na geração do arquivo CNAB/SISPAG:<br> 1 = Conta Corrente<br> 2 = Conta Poupança
* <strong style="color: #FF6000;">Forma Pagto:</strong>:  informe o tipo do pagamento que será gerado no arquivo CNAB/SISPAG, este campo será utilizado para filtro do funcionário na geração:<br> 1 = Depósito (Crédito em Conta Corrente, Poupança, DOC, TED)<br> 2 = Ordem de Pagamento<br> 3 = Cartão Salário
* <strong style="color: #FF6000;">Cta.Dep.Sal</strong>: informe o número da conta, sem o dígito verificador, para depósito do salário.
* <strong style="color: #FF6000;">Díg. Conta</strong>: informe o dígito verificador da conta.

</div>
</details>


</div>
