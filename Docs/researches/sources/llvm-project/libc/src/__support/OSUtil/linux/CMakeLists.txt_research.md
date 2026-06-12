# Research: sources/llvm-project/libc/src/__support/OSUtil/linux/CMakeLists.txt

## Purpose
Defines Linux OS utility targets, including base utility support, auxv, sysinfo, vDSO symbol support, and vDSO object support.

## Important APIs/Data Structures
Targets include `linux_util`, `auxv`, `sysinfo`, `vdso_sym`, and `vdso`, plus architecture-specific subdirectories and syscall wrappers.

## Control Flow
CMake returns if the architecture subdirectory is absent, adds architecture and syscall wrapper subdirectories, then declares object/header libraries with dependencies on syscall support, fcntl types, auxv/mmap headers, callonce, futex word type, ELF/link/time types, and vDSO architecture configuration.

## Dependencies
Dependencies include common support, `cpp::string_view`, `ErrorOr`, fcntl and flock type headers, syscall numbers, Linux syscall wrappers, optional/array/bit helpers, callonce, ELF/link macros, and time-related type headers.

## Integration Points
The parent OSUtil build aliases `linux_util` as `osutil`. Other libc Linux features use `auxv`, `sysinfo`, and `vdso` targets directly.

## Risks
Linux utility availability is gated on architecture subdirectory presence. This file references targets and files outside the work item, so integration depends on the broader Linux OSUtil tree.

## Test/Build Signals
Linux builds should verify architecture-specific utility targets, syscall wrapper targets, `linux_util`, `auxv`, and `vdso` dependencies all resolve.
