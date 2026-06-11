# Research: sources/llvm-project/clang/test/Sema/builtins-wasm.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/builtins-wasm.c`
Purpose: semantic validation for WebAssembly reference-type and table builtins, plus function-pointer signature testing. Important symbols include `__builtin_wasm_ref_null_*`, `ref_is_null_extern`, table size/grow/fill/copy builtins, and `__builtin_wasm_test_function_pointer_signature`; the file uses `_Generic` static assertions to check return types and `MULTIVALUE` to gate ABI-specific rejections for struct parameter/return function pointers. Dependencies/config: `wasm32`, `+reference-types`, optional experimental multivalue ABI. Risk/study note: this file tests both exotic builtin argument categories (“WebAssembly table”, `externref`) and ABI-level restrictions on indirect call signatures.
