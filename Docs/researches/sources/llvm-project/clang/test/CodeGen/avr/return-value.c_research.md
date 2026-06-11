# Research: sources/llvm-project/clang/test/CodeGen/avr/return-value.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/avr/return-value.c`
Purpose: ABI test for AVR versus avrtiny return conventions for small/medium/large structs and `long long`. Key symbols are `foo10`, `foo06`, `foo04`, `fooi64`, and structs `s10`, `s06`, `s04`. Integration role is return-value calling convention conformance; risk is high because hidden sret rules differ by subtarget and aggregate size.
