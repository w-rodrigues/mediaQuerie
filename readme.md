# RESPONSIVIDADE

    Realizando um projeto para pratica 
    e compreendimento de responsividade.

## Conhecimentos. 

    Sempre faça um arquivo Global para poder aplicar o estilo
    a todas as coisas que vão se manter padrão no seu projeto. 

### Mobile First

    Desenvolva para mobile primeiro. 
    Pense no layout pra dispositivos menores primeiro e depois para dispositivos maiores. 

### Usando o MediaQuerie

    Use @media para iniciar 
    Defina a min-width 
    E depois pense na pagina

#### Tablet

@media (min-width: 768px) {
    .conteudo {
        width: 70%;

        .grid-container{
            grid-template-columns: repeat(2, 1fr);
        }
    }
}

#### Pc

@media (min-width: 1024px) {
    .conteudo {
        width: 50%;

        .grid-container{
            grid-template-columns: repeat(5, 1fr);
        }
    }
}

