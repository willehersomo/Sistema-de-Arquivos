# BrenimFS: simulador de sistema de arquivos

Aplicação em C que simula um sistema de arquivos simples, inspirado no **EXT3/EXT4** (com inodes, blocos e bitmap), e oferece uma **shell interativa** no estilo Linux para manipulá-lo.

O projeto foi desenvolvido para as disciplinas de **Estrutura de Dados** e **Sistemas Operacionais**, durante a graduação. O relatório está em [`Estrutura de Dados.docx.pdf`](Estrutura%20de%20Dados.docx.pdf).

## Funcionalidades

Ao iniciar, a shell pede o nome de usuário. Se ainda não existir um disco, ela pergunta se deve **formatar** um novo. O prompt segue o estilo do Linux:

```
usuario@BrenimFS:/docs$
```

| Comando | Descrição |
|---------|-----------|
| `help` | mostra a ajuda |
| `ls` | lista arquivos e diretórios do diretório atual |
| `mkdir <nome>` | cria um diretório |
| `cd <caminho>` | muda de diretório (aceita `..`, `/` e subdiretórios) |
| `pwd` | mostra o caminho absoluto atual |
| `touch <nome>` | cria um arquivo e lê o conteúdo do teclado (`Ctrl+D` para salvar) |
| `cat <nome>` | mostra o conteúdo de um arquivo |
| `rm <nome>` | remove um arquivo ou um diretório vazio |
| `stat` | mostra o espaço livre e o uso de blocos |
| `exit` / `shutdown` | salva o estado do disco e fecha a shell |

## Como funciona

O "disco" é guardado em arquivos dentro da pasta `fs/`:

| Arquivo | Conteúdo |
|---------|----------|
| `superblock.dat` | metadados: tamanho da partição, tamanho do bloco, totais e inode raiz |
| `inodes.dat` | tabela de inodes |
| `blocks.dat` | blocos de dados |
| `bitmap.dat` | mapa de blocos livres e ocupados |

Parâmetros da partição:
- partição de **10 KB**, com blocos de **128 bytes** (80 blocos e 80 inodes);
- cada **inode** guarda o tipo (arquivo ou diretório), o tamanho e até **8 ponteiros diretos** para blocos;
- cada **diretório** guarda entradas (nome de até 14 caracteres e número do inode) ligadas como uma **lista encadeada** pelo campo `indice_proximo`;
- o **espaço livre** é controlado por um **bitmap**.

### Organização do código

| Arquivo | Responsabilidade |
|---------|------------------|
| `main.c` | montagem e formatação do disco, leitura do usuário e loop da shell |
| `estruturas.h` | structs `SUPER_BLOCO`, `INODE`, `ENTRADA_DIRETORIO` e `SISTEMA_ARQUIVOS` |
| `fs_nucleo.h` | operações de baixo nível: formatar, montar, ler e gravar inodes e blocos |
| `fs_utils.h` | funções auxiliares: busca em diretórios, caminhos, alocação |
| `bitmap.h` | gerenciamento do mapa de espaço livre |
| `comandos.h` | implementação dos comandos da shell |

## Como compilar e executar

```bash
gcc main.c -o brenimfs
./brenimfs
```

> Feito para rodar no **Linux**. A pasta `fs/` do repositório já traz um disco de exemplo. Para começar do zero, apague o conteúdo dela e o programa vai oferecer a formatação.
