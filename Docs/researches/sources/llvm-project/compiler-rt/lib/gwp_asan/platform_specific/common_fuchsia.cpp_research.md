# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/platform_specific/common_fuchsia.cpp

## Purpose
This file provides Fuchsia's implementation of the shared `getThreadID()` hook.

## Important APIs/Data Structures
It implements `gwp_asan::getThreadID()` and returns `kInvalidThreadID`.

## Control Flow
There is no branching. The function always reports that thread IDs are unavailable because allocation traces are not yet supported on Fuchsia in this path.

## Dependencies
It depends on `gwp_asan/common.h` for the function declaration and invalid-thread constant.

## Integration Points
Allocation/deallocation metadata recording calls this function when storing thread IDs. Fuchsia crash reports therefore cannot rely on meaningful thread IDs from this implementation.

## Risks
Diagnostics lose per-thread attribution on Fuchsia. Any later Fuchsia backtrace/thread support must update this file and tests.

## Test/Build Signals
Fuchsia builds validate linkage. Metadata tests on Fuchsia should expect invalid thread IDs.
