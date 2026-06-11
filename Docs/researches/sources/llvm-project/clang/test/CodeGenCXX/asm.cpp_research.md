# Research: sources/llvm-project/clang/test/CodeGenCXX/asm.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/asm.cpp`
- Purpose: Checks temporary and block-capture destruction around inline asm operand evaluation.
- Key points: in `bar`, the temporary from `foo(a)` must be destroyed after the asm call; in `TestTemplate::foo0`, destruction must occur between two asm statements; in `foo1`, the captured block copy of `A` must be destroyed at end of the enclosing scope. Risks/study notes: this is a lifetime-ordering test, not an asm semantics test.
