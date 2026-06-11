# Research: sources/llvm-project/clang/test/Driver/Inputs/hip.h

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/Inputs/hip.h`
Purpose: minimal HIP runtime shim for driver/frontend tests. Important symbols are attribute macros (`__global__`, `__device__`, etc.), `dim3`, `hipStream_t`, `hipConfigureCall`, `__hipPushCallConfiguration`, and `hipLaunchKernel`. Risk/study: intentionally incomplete and only suitable for syntax/driver coverage, not semantic HIP API fidelity.
