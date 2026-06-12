# Research: sources/linux/arch/loongarch/include/uapi/asm/Kbuild

## Purpose
Lists the LoongArch UAPI syscall-number headers that must be exported to userspace during header installation.

## Important APIs/Data Structures
The file is mostly declarative; its main API is the set of constants, build variables, or layout definitions in the file body.

## Control Flow
There is no runtime control flow. The file feeds kbuild/header-export logic by naming which generated syscall headers or ABI-specific syscall feature lists belong to the LoongArch userspace interface.

## Dependencies
The file has no direct `#include` dependencies; its semantics are mostly encoded in build variables or pure assembly/linker syntax.

## Integration Points
Its integration point is the build/export pipeline rather than runtime code: tools that generate syscall headers or install UAPI headers consume these declarations.

## Risks
Because this is UAPI, field reordering or constant drift can break userspace even if the kernel itself still builds.

## Test/Build Signals
The strongest signal is successful header export/userspace build compatibility, especially whether generated syscall/UAPI headers install cleanly and are consumed by libc/tooling without ABI mismatches.
