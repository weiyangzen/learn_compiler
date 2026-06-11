# Research: sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-funcref.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-funcref.c`
- Purpose/config: Broader `funcref` CodeGen test under `wasm32` with `+reference-types`, covering null builtin generation, plain identity/pass-through, casting a plain function pointer to `funcref`, direct calls through `funcref`, and calling a builtin-returning function pointer.
- Integration/risks/study notes: Important symbols are `funcref_t`, `fn_funcref_t`, `fn_t`, `__builtin_wasm_ref_null_func`, and the checked `addrspacecast` to `addrspace(20)`. Good study file for the distinction between ordinary code pointers and wasm funcref values; risk is brittleness around exact alloca/load form because checks are O0-like.
