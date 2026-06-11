# Research: sources/llvm-project/clang/test/CIR/CodeGen/save-temps.c

Source group: `group-005061-9cb7958c2be6`
Grouped report: `Docs/researches/groups/group-005061-9cb7958c2be6_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/save-temps.c`
Purpose: verifies driver behavior for `-save-temps=obj` with `-fclangir`, specifically creation of `.cir` and `.mlir` intermediates. Important symbols/config are the run lines, `foo`, and the content checks for `cir.func`/`cir.return` vs `llvm.func`/`llvm.return`. Integration role: this is a pipeline/tooling test, not a language semantics test. Risks/study notes: failures here likely indicate driver/plumbing regressions rather than CIR IR bugs.
