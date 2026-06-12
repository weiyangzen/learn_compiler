# Research: sources/linux/arch/loongarch/include/uapi/asm/reg.h

## Purpose
Publishes the LoongArch register index constants used across userspace ptrace, signal, and core-dump tooling.

## Important APIs/Data Structures
Notable macros/constants: `__UAPI_ASM_LOONGARCH_REG_H`, `LOONGARCH_EF_R0`, `LOONGARCH_EF_R1`, `LOONGARCH_EF_R2`, `LOONGARCH_EF_R3`, `LOONGARCH_EF_R4`, `LOONGARCH_EF_R5`, `LOONGARCH_EF_R6`, `LOONGARCH_EF_R7`, `LOONGARCH_EF_R8`.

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
