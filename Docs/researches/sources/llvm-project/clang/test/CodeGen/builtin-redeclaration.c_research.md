# Research: sources/llvm-project/clang/test/CodeGen/builtin-redeclaration.c

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-redeclaration.c`
PR45410 regression for local `extern` redeclarations that conflict with builtin signatures, using `exp`. It ensures such redeclarations are treated as non-builtin and do not inherit builtin call shape or `const`/`-fno-math-errno` attributes, avoiding wrong-code or crashes from mismatched prototypes.
