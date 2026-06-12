# Research: sources/linux/arch/loongarch/include/uapi/asm/signal.h

## Purpose
Publishes the LoongArch userspace signal ABI glue.

## Important APIs/Data Structures
Notable macros/constants: `_UAPI_ASM_SIGNAL_H`, `MINSIGSTKSZ`, `SIGSTKSZ`.

## Control Flow
There is no kernel-internal runtime flow here; the file defines stable ABI layout and constant choices that userspace and the kernel must interpret identically.

## Dependencies
Direct dependencies visible in this file include `asm-generic/signal.h`.

## Integration Points
The primary integration boundary is userspace: libc, debuggers, VMM tooling, perf/BPF tools, and other ABI consumers must match the constants and layouts exactly.

## Risks
Because this is UAPI, field reordering or constant drift can break userspace even if the kernel itself still builds.

## Test/Build Signals
The strongest signal is successful header export/userspace build compatibility, especially whether generated syscall/UAPI headers install cleanly and are consumed by libc/tooling without ABI mismatches.
