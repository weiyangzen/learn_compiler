# Research: sources/llvm-project/clang/test/CodeGenCXX/windows-on-arm-itanium-thread-local.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/windows-on-arm-itanium-thread-local.cpp`
Purpose: verify that ARM Windows Itanium TLS wrapper calls preserve the target calling convention when accessing a `thread_local` variable. Important symbols are TLS `c`, `g()`, `f(void*)`, and the expected `arm_aapcs_vfpcc` call to `_ZTWL1c`. Dependencies are TLS access lowering and ARM calling conventions on the Windows Itanium target. Study note: the issue is not TLS semantics themselves, but ABI-correct wrapper invocation.
