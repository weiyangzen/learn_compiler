# Research: sources/llvm-project/lldb/unittests/Process/Utility/RegisterContextFreeBSDTest.cpp

## Purpose
This host-conditional file validates LLDB FreeBSD register descriptions against native FreeBSD register structs for x86_64, i386, ARM, AArch64, and PowerPC where available.

## Important APIs and Data Structures
It uses `RegisterContextFreeBSD_x86_64`, `RegisterContextFreeBSD_i386`, `RegisterContextFreeBSD_powerpc32`, `RegisterInfoPOSIX_arm`, `RegisterInfoPOSIX_arm64`, `RegisterInfoInterface`, native structs such as `reg`, `dbreg`, `fpreg`, and LLDB register enum constants.

## Control Flow
Helper `GetRegParams` returns byte offset and size for a register. Macros compare LLDB register metadata to `offsetof` and `sizeof` native OS structs. Preprocessor guards compile architecture-specific tests only when matching native headers and types are available.

## Dependencies
Dependencies include FreeBSD machine register headers, LLDB process utility register contexts, architecture register enums, GoogleTest, and GoogleMock.

## Integration Points
The file validates that LLDB register metadata aligns with FreeBSD kernel/user register layouts used for native debugging and core files.

## Risks
It must be built on FreeBSD with matching architecture headers. Native ABI/header changes require expected offset updates. A known x86 FXSAVE abridged tag-size bug is preserved in expectations.

## Test/Build Signals
Passing on each architecture signals LLDB's GPR, FPR, and debug-register offsets/sizes match FreeBSD native structs.
