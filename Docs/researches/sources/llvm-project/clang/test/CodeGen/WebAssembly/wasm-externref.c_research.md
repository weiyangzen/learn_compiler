# Research: sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-externref.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-externref.c`
- Purpose/config: Simple CodeGen test for passing `__externref_t` values under `wasm32-unknown-unknown` with `+reference-types`. `externref_t` is typedef’d and passed through `handle` into `helper`.
- Integration/risks/study notes: Verifies that the value is stored/loaded as `ptr addrspace(10)` before the call, so the address-space model for extern references is preserved through ordinary parameter handling. Minimal scope: it tests frontend lowering of an argument path, not builtin or call-indirect behavior.
