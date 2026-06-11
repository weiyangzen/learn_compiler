# Research: sources/llvm-project/clang/test/Analysis/blocks-nrvo.c

Source group: `group-005036-08adae152795`
Grouped report: `Docs/researches/groups/group-005036-08adae152795_research.md`

## `sources/llvm-project/clang/test/Analysis/blocks-nrvo.c`
Purpose: no-crash regression for returning a struct from inside a block expression. Key symbols/config: typedef `S`, block in `foo` with `return s;`, `-fblocks`, `expected-no-diagnostics`. Integration role: protects NRVO/return-value plumbing in block contexts. Risk/study note: stability-only.
