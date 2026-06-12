# Research: sources/llvm-project/libc/src/__support/OSUtil/linux/arm/CMakeLists.txt

## Purpose
Declares Linux ARM syscall and vDSO configuration header libraries.

## Important APIs/Data Structures
Targets are `linux_arm_util` for `syscall.h` and `vdso` for `vdso.h`.

## Control Flow
CMake creates both header libraries with common support and vDSO symbol dependencies.

## Dependencies
Dependencies include common support, `cpp::string_view`, and `OSUtil/linux/vdso_sym`.

## Integration Points
Linux generic syscall and vDSO code include these headers for ARM builds.

## Risks
Thumb and ARM syscall ABI differences are handled in `syscall.h`; builds must define the correct mode macros.

## Test/Build Signals
ARM and Thumb builds should verify both syscall and vDSO headers compile.
