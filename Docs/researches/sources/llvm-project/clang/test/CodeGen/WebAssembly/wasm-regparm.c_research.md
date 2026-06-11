# Research: sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-regparm.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-regparm.c`
- Purpose/config: Syntax/diagnostic test showing `__attribute__((regparm(2)))` is invalid on both `wasm32` and `wasm64`. The function body is irrelevant; only the expected error matters.
- Integration/risks/study notes: This is platform-constraint validation in the frontend rather than CodeGen. Useful as a guard against accidentally accepting x86-specific calling-convention attributes on WebAssembly.
