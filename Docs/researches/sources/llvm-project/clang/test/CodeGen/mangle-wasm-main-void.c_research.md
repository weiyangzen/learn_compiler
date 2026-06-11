# Research: sources/llvm-project/clang/test/CodeGen/mangle-wasm-main-void.c

Source group: `group-005769-b7acb3fbb030`
Grouped report: `Docs/researches/groups/group-005769-b7acb3fbb030_research.md`

## `sources/llvm-project/clang/test/CodeGen/mangle-wasm-main-void.c`
Purpose: verifies wasm `main(void)` handling. It checks that Clang emits `@main` plus a hidden alias `@__main_void = ... @main`. Integration role: this is the zero-argument side of the wasm entry-point naming convention. Study note: it complements the argc/argv variants and documents that aliasing, not renaming, is used here.
