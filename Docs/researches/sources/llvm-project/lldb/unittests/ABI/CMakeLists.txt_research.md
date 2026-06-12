# Research: sources/llvm-project/lldb/unittests/ABI/CMakeLists.txt

## Purpose
Controls inclusion of ABI-specific LLDB unit tests.

## Important APIs/data structures
Uses an `if ("AArch64" IN_LIST LLVM_TARGETS_TO_BUILD)` guard and `add_subdirectory(AArch64)`.

## Control flow
During CMake configuration, the AArch64 test directory is added only when the LLVM build includes the AArch64 target.

## Dependencies
Depends on the LLVM CMake variable `LLVM_TARGETS_TO_BUILD` and the child `AArch64` directory.

## Integration points
Integrated by the top-level LLDB unittests CMake file via `add_subdirectory(ABI)`.

## Risks
The conditional keeps unsupported target tests out of builds, but it also means missing AArch64 coverage in builds that omit that target is expected rather than a failure.

## Test/build signals
Build signal is conditional discovery of `ABIAArch64Tests`; no standalone runtime behavior exists in this file.
