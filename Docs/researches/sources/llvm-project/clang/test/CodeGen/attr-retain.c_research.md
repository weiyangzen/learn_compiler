# Research: sources/llvm-project/clang/test/CodeGen/attr-retain.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-retain.c`
Purpose: verifies `retain` lowering to `llvm.used`/`llvm.compiler.used` metadata across constants, locals, globals, functions, `static`, `used`, and custom sections. Key symbols are `c0`, `foo.l0`, `g0`..`g4`, `f0`..`f2`. Integration is linker-retention signaling with binary-format-specific backend behavior deferred; risk is that exact placement between `llvm.used` and `llvm.compiler.used` is delicate.
