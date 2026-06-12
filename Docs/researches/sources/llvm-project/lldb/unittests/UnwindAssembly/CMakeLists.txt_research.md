# Research: sources/llvm-project/lldb/unittests/UnwindAssembly/CMakeLists.txt

## Purpose
This parent CMake file selects architecture-specific unwind assembly unit-test subdirectories based on LLVM target availability.

## Important APIs/Data Structures
It checks `${LLVM_TARGETS_TO_BUILD}` for `AArch64`, `PowerPC`, and `X86`, then adds `ARM64`, `PPC64`, `x86`, or `x86-but-no-x86-target` subdirectories.

## Control Flow
If AArch64 is enabled, ARM64 tests are added. If PowerPC is enabled, PPC64 tests are added. If X86 is enabled, the full x86 tests are added; otherwise, a reduced x86-negative test target is added.

## Dependencies
The file depends on CMake list membership checks and subdirectory CMake files for each architecture.

## Integration Points
It gates architecture-specific LLDB unwind tests so the build only includes tests compatible with available LLVM backends.

## Risks
Backend list naming must match LLVM conventions. The fallback x86-negative tests intentionally run when X86 is absent, so that subdirectory must not require X86 target components.

## Test/Build Signals
Configuration or build failures indicate mismatched target-gating logic or architecture test directories that do not respect available LLVM targets.
