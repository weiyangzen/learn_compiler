# Research: sources/llvm-project/clang/test/AST/ast-dump-riscv-attributes.cpp

Source group: `group-005028-71404d51c3e4`
Grouped report: `Docs/researches/groups/group-005028-71404d51c3e4_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-riscv-attributes.cpp`
- Purpose: narrow AST dump test for RISC-V interrupt attributes, specifically GNU-style attributes in pre-C23 syntax and C23 attribute syntax.
- Important symbols/config: `pre_c23`, `in_c23`; `RUN` uses `-triple riscv64 -std=c23 -x c -ast-dump-filter c23`; checks assert `RISCVInterruptAttr supervisor` and absence of a spurious `machine` attribute.
- Dependencies: RISC-V target support, GNU/C23 attribute parsing, AST attr dumping, `FileCheck`.
- Integration role: confirms both attribute syntaxes lower to the same AST attribute and that filtering isolates the relevant functions.
- Risks: small test but target-attribute naming or pretty-print changes will break it immediately.
- Study notes: the file is effectively a parser/AST-attr equivalence check rather than a semantic codegen test.
