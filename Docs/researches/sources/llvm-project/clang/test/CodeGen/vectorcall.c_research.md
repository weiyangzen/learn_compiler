# Research: sources/llvm-project/clang/test/CodeGen/vectorcall.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/vectorcall.c`
Purpose: comprehensive Windows `__vectorcall` ABI coverage across x86/x64, small/large aggregates, HFAs, HVAs, odd-size vectors, return values, and register exhaustion order. Symbols `v1`-`v5`, `hfa1`-`hfa5`, `hva1`-`hva8`, `AddParticles`, `HVAAnywhere`, and the indirect vector/fp helpers exercise the classification logic; risk is very high in register assignment order and indirect/byval fallback rules.
