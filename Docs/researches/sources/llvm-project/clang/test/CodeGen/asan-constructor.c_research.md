# Research: sources/llvm-project/clang/test/CodeGen/asan-constructor.c

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/asan-constructor.c`
Purpose: verifies ASan module constructor priority in `@llvm.global_ctors`, including the special Emscripten priority. Important configuration is `-fsanitize=address` and the wasm32 triple check prefix. Integration role is sanitizer runtime registration setup; risk is wrong ctor ordering, which can break ASan initialization relative to other globals.
