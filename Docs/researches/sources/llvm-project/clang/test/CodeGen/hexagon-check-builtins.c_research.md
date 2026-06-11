# Research: sources/llvm-project/clang/test/CodeGen/hexagon-check-builtins.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/hexagon-check-builtins.c`
Purpose: syntax/semantic diagnostic test for Hexagon builtin immediate-argument validation. Symbols are `foo` and `bar`, using `__builtin_HEXAGON_S4_extract` and `__builtin_HEXAGON_L2_loadri_pci` with out-of-range and misaligned arguments. Dependencies are builtin signature metadata and front-end constant-range checking under `-fsyntax-only -verify`. Integration role is diagnostic quality; risk is accepting invalid encodings or issuing incomplete errors.
