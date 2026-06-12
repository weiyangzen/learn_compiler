# Research: sources/llvm-project/bolt/test/runtime/AArch64/pacret-eh-function-split.cpp

## Purpose
This test checks that BOLT emits correct pointer-authentication return-address CFI when splitting an exception-throwing AArch64 function.

## Important APIs and Data Structures
Important functions are `foo()` and `main()`, with a marker label `split` used by fdata. The key CFI concept is `.cfi_negate_ra_state` preservation across hot/cold split exception paths.

## Control Flow
The test builds with `-mbranch-protection=pac-ret`, generates profile data that forces a split before `foo`, runs BOLT with `--split-functions --split-eh`, checks the printed split location, and executes the rewritten binary.

## Dependencies
It depends on AArch64 PACRET code generation, C++ exceptions, `link_fdata`, BOLT function splitting, and FileCheck.

## Integration Points
It integrates pointer-authenticated return unwinding with BOLT's hot/cold splitting and exception table updates.

## Risks
Splitting at the wrong instruction would fail to exercise unwind from cold code. Missing negate-RA-state CFI can break exception unwinding on PACRET binaries.

## Test/Build Signals
Signals are the split marker printed before `bl __cxa_throw@PLT` and runtime output `Exception caught: Exception from foo().`
