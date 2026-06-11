# Research: sources/llvm-project/clang/test/CodeGen/mangle-wasm-main-noproto.c

Source group: `group-005769-b7acb3fbb030`
Grouped report: `Docs/researches/groups/group-005769-b7acb3fbb030_research.md`

## `sources/llvm-project/clang/test/CodeGen/mangle-wasm-main-noproto.c`
Purpose: verifies wasm `main` canonicalization for old-style K&R non-prototype definitions. The source defines `int main(argc, argv) int argc; char* argv[];`, and the check ensures Clang emits `@__main_argc_argv` rather than the alias form `__main_void`. Integration role: it protects wasm runtime entry-point naming for non-prototype C. Risk: this area is easy to regress when normalizing `main` signatures.
