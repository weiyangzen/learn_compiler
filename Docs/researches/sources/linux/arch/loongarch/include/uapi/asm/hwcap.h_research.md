# Research: sources/linux/arch/loongarch/include/uapi/asm/hwcap.h

## Purpose
Declares LoongArch ELF hardware capability bits that userspace loaders inspect to detect ISA extensions.

## Important APIs/Data Structures
Notable macros/constants: `_UAPI_ASM_HWCAP_H`, `HWCAP_LOONGARCH_CPUCFG`, `HWCAP_LOONGARCH_LAM`, `HWCAP_LOONGARCH_UAL`, `HWCAP_LOONGARCH_FPU`, `HWCAP_LOONGARCH_LSX`, `HWCAP_LOONGARCH_LASX`, `HWCAP_LOONGARCH_CRC32`, `HWCAP_LOONGARCH_COMPLEX`, `HWCAP_LOONGARCH_CRYPTO`.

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
