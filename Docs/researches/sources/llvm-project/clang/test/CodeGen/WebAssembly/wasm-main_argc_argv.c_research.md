# Research: sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-main_argc_argv.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-main_argc_argv.c`
- Purpose/config: Confirms that `main(int argc, char **argv)` is renamed to `@__main_argc_argv` in emitted LLVM IR for `wasm32`.
- Integration/risks/study notes: This is the positive case matching `wasm-call-main.c`; together they cover definition-side and call-side name mangling for `main`. Only signature/name lowering is exercised.
