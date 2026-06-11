# Research: sources/llvm-project/clang/test/CodeGenCXX/wasm-reftypes-mangle.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/wasm-reftypes-mangle.cpp`
Purpose: confirm C++ codegen and mangling for WebAssembly reference types (`__funcref`, `__externref_t`) does not crash and produces the expected address-space/mangled signatures. Important symbols are `funcref_t`, globals `fptr`/`fpt2`, and functions `f1`/`f2`. Dependencies are Wasm reference-types target feature and mangling/type lowering for addrspace(20) function references. Study note: this is mostly a crash-proofing and mangling smoke test.
