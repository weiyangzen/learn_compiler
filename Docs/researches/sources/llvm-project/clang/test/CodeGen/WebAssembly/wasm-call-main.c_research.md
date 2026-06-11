# Research: sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-call-main.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-call-main.c`
- Purpose/config: Verifies that an `argc/argv`-form `main` declaration is mangled even when only declared, not defined, in the translation unit. `foo()` calls `main(0, NULL)` and the check expects a call to `@__main_argc_argv`.
- Integration/risks/study notes: The only dependency is `<stddef.h>` for `NULL`. This is a focused name-lowering integration test between semantic `main` handling and IR emission; coverage is narrow and does not test the no-arg form.
