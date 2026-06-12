# Research: sources/linux/arch/loongarch/include/uapi/asm/kvm_para.h

## Purpose
Exposes LoongArch paravirtualization ABI details shared with guest userspace and toolchains.

## Important APIs/Data Structures
Notable macros/constants: `_UAPI_ASM_KVM_PARA_H`, `CPUCFG_KVM_BASE`, `CPUCFG_KVM_SIZE`, `CPUCFG_KVM_SIG`, `KVM_SIGNATURE`, `CPUCFG_KVM_FEATURE`, `KVM_FEATURE_IPI`, `KVM_FEATURE_STEAL_TIME`, `KVM_FEATURE_PREEMPT`, `KVM_FEATURE_VIRT_EXTIOI`.

## Control Flow
There is no kernel-internal runtime flow here; the file defines stable ABI layout and constant choices that userspace and the kernel must interpret identically.

## Dependencies
Direct dependencies visible in this file include `linux/types.h`.

## Integration Points
The primary integration boundary is userspace: libc, debuggers, VMM tooling, perf/BPF tools, and other ABI consumers must match the constants and layouts exactly.

## Risks
Because this is UAPI, field reordering or constant drift can break userspace even if the kernel itself still builds.

## Test/Build Signals
The strongest signal is successful header export/userspace build compatibility, especially whether generated syscall/UAPI headers install cleanly and are consumed by libc/tooling without ABI mismatches.
