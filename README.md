# Sistema Bancário em Python

Simulador de caixa eletrônico executado no terminal, com registro das
movimentações em CSV e análise dos dados com Pandas e NumPy.

## Funcionalidades

- Consulta de saldo
- Depósito e saque, com validação de valor e de saldo
- Extrato da sessão
- Gráfico da evolução do saldo na sessão (Matplotlib)
- Relatório a partir do histórico em CSV:
  - total por tipo de movimentação
  - estatísticas descritivas dos valores
  - saldo médio, maior, menor e desvio padrão
  - variação entre movimentações

## Tecnologias

Python 3 · Pandas · NumPy · Matplotlib · CSV

## Como executar

```bash
pip install pandas numpy matplotlib
python sistema_bancario.py
```

## Arquivos

- `sistema_bancario.py`: código principal
- `extrato_movimentacao.csv`: histórico de exemplo, com dados fictícios

