# Research: sources/llvm-project/clang/test/CodeGenCXX/arm64-generated-fn-attr.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/arm64-generated-fn-attr.cpp`
- Purpose: Ensures Clang-generated helper functions inherit AArch64 branch protection / pointer-authentication attributes.
- Key points: thread-local access and `noexcept` force generation of `__cxx_global_var_init`, `__tls_init`, TLS wrappers, and `__clang_call_terminate`; checks cover both `-mbranch-target-enforce -msign-return-address=all` and explicit `-fptrauth-*` modes. Study note: analogous to the ARM PACBTI test, but for AArch64 protection features.
