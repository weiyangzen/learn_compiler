# Research: sources/linux/arch/loongarch/include/uapi/asm/kvm.h

## Purpose
Defines the LoongArch KVM userspace ABI: register IDs, ioctl data structures, interrupt state, and VM/vCPU capability payloads.

## Important APIs/Data Structures
Key types: `kvm_regs`, `kvm_fpu`, `kvm_fpureg`, `kvm_debug_exit_arch`, `kvm_guest_debug_arch`, `kvm_sync_regs`, `kvm_sregs`, `kvm_iocsr_entry`. Notable macros/constants: `__UAPI_ASM_LOONGARCH_KVM_H`, `__KVM_HAVE_IRQ_LINE`, `KVM_COALESCED_MMIO_PAGE_OFFSET`, `KVM_DIRTY_LOG_PAGE_OFFSET`, `KVM_GUESTDBG_USE_SW_BP`, `KVM_REG_LOONGARCH_GPR`, `KVM_REG_LOONGARCH_CSR`, `KVM_REG_LOONGARCH_KVM`, `KVM_REG_LOONGARCH_FPSIMD`, `KVM_REG_LOONGARCH_CPUCFG`.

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
