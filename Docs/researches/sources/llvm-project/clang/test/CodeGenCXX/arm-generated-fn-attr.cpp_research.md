# Research: sources/llvm-project/clang/test/CodeGenCXX/arm-generated-fn-attr.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/arm-generated-fn-attr.cpp`
- Purpose: Checks that Clang-generated helper functions inherit ARM target-feature attributes, specifically with and without `+pacbti`.
- Key points: `thread_local Example var1`, external `var2`, and `noexcept testfn()` force emission of `__cxx_global_var_init`, `__tls_init`, `_ZTW4var1`, `_ZTW4var2`, and `__clang_call_terminate`; all must carry the same target feature string as user code. Study note: this guards against silently generating helpers with mismatched codegen attributes.
