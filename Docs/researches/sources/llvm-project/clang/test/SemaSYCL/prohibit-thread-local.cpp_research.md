# Research: sources/llvm-project/clang/test/SemaSYCL/prohibit-thread-local.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSYCL/prohibit-thread-local.cpp`
Purpose: rejects thread-local storage when referenced/emitted for SYCL device code. Important symbols: namespace-scope `thread_local` vars, static thread_local members in `S/T`, `foo`, `usage`, `kernel_single_task`. Dependencies: `-fsycl-is-device -triple spir64 -verify`. Integration role: ensures unsupported TLS surfaces both at declaration-in-device code and at use sites reached from kernels. Risks: distinction between unused declarations and emitted/used entities is subtle. Study notes: some TLS declarations are only diagnosed when actually referenced from device-emitted code.
