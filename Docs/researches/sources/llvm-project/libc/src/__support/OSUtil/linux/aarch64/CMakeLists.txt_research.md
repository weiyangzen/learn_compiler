# Research: sources/llvm-project/libc/src/__support/OSUtil/linux/aarch64/CMakeLists.txt

## Purpose
Declares Linux AArch64 syscall and vDSO configuration header libraries.

## Important APIs/Data Structures
Targets are `linux_aarch64_util` for `syscall.h` and `vdso` for `vdso.h`.

## Control Flow
CMake creates both header libraries with common support and vDSO symbol dependencies.

## Dependencies
Dependencies include common support, `cpp::string_view`, and `OSUtil/linux/vdso_sym`.

## Integration Points
Linux generic syscall and vDSO code include these architecture-specific headers for AArch64 builds.

## Risks
The target name `vdso` is local to this subdirectory and must match parent dependency syntax. Missing symbol mappings in `vdso.h` disable vDSO lookup for that symbol.

## Test/Build Signals
AArch64 Linux builds should verify syscall and vDSO headers are selected and compile.
