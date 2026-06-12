# Research: sources/linux/arch/loongarch/include/uapi/asm/auxvec.h

## Purpose
Defines LoongArch auxiliary-vector entries exposed to userspace ELF loaders and libc startup code.

## Important APIs/Data Structures
Notable macros/constants: `__ASM_AUXVEC_H`, `AT_SYSINFO_EHDR`, `AT_VECTOR_SIZE_ARCH`.

## Control Flow
There is no kernel-internal runtime flow here; the file defines stable ABI layout and constant choices that userspace and the kernel must interpret identically.

## Dependencies
The file has no direct `#include` dependencies; its semantics are mostly encoded in build variables or pure assembly/linker syntax.

## Integration Points
The primary integration boundary is userspace: libc, debuggers, VMM tooling, perf/BPF tools, and other ABI consumers must match the constants and layouts exactly.

## Risks
Because this is UAPI, field reordering or constant drift can break userspace even if the kernel itself still builds.

## Test/Build Signals
The strongest signal is successful header export/userspace build compatibility, especially whether generated syscall/UAPI headers install cleanly and are consumed by libc/tooling without ABI mismatches.
