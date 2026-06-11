# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-thunks.cpp

Source group: `group-005790-547ca0dbd123`
Grouped report: `Docs/researches/groups/group-005790-547ca0dbd123_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-thunks.cpp`
Purpose: checks non-virtual and deleting-dtor thunk mangling/codegen for multiple inheritance, covariant returns, virtual bases, and internal-linkage classes. Important symbols are `C`’s secondary-base thunks (`??_EC...`, `?public_f@C@@W3...`), covariant-return thunks for `E/H/I::goo`, and the internal-linkage thunk in the anonymous namespace. Integration role: ensures MS ABI thunk emission adjusts `this` or return pointers correctly and gives them the right linkage; risk is concentrated in mangling differences between x86/x64 and in virtual-base return adjustment code, and study should start with `C` for pure `this` thunks and `E/I/H` for covariant returns.
