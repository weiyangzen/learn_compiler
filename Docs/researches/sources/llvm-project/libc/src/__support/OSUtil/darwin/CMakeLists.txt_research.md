# Research: sources/llvm-project/libc/src/__support/OSUtil/darwin/CMakeLists.txt

## Purpose
Defines Darwin OS utility targets and includes architecture-specific syscall support.

## Important APIs/Data Structures
The build adds the architecture subdirectory and declares `darwin_util` with `exit.cpp`, `io.h`, and `syscall.h`.

## Control Flow
CMake returns if the target architecture subdirectory is absent, adds it, then creates `darwin_util` depending on the architecture-specific Darwin utility target.

## Dependencies
Dependencies include common support, `cpp::string_view`, and syscall headers.

## Integration Points
The parent OSUtil build aliases `darwin_util` as the platform `osutil`.

## Risks
Only architectures with subdirectories are supported. Target naming must match `.aarch64.darwin_aarch64_util` style.

## Test/Build Signals
Darwin AArch64 builds should confirm target creation and linkage of syscall, exit, and stderr helpers.
