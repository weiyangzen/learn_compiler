# Research: sources/linux/tools/arch/mips/include/uapi/asm/kvm.h

## Purpose
This UAPI header defines MIPS-specific KVM userspace ABI structures and register IDs. It covers core registers, one-reg ID namespaces for GP/CP0/KVM/FPU/MSA state, timer control registers, debug exit state, and interrupt injection.

## Important APIs/Data Structures
- `struct kvm_regs` exposes 32 GPRs, HI, LO, and PC as 64-bit fields, with 32-bit CPUs sign-extending into the lower bits.
- `struct kvm_fpu`, `struct kvm_guest_debug_arch`, `struct kvm_sync_regs`, and `struct kvm_sregs` are placeholder or empty ABI structs.
- Register namespaces include `KVM_REG_MIPS_GP`, `KVM_REG_MIPS_CP0`, `KVM_REG_MIPS_KVM`, and `KVM_REG_MIPS_FPU`.
- GP register IDs cover `KVM_REG_MIPS_R0` through `R31`, `HI`, `LO`, and `PC`.
- KVM timer registers include `KVM_REG_MIPS_COUNT_CTL`, `KVM_REG_MIPS_COUNT_RESUME`, and `KVM_REG_MIPS_COUNT_HZ`.
- FPU/MSA macros include `KVM_REG_MIPS_FPR_32()`, `KVM_REG_MIPS_FPR_64()`, `KVM_REG_MIPS_VEC_128()`, FCR IDs, and MSA control IDs.
- `struct kvm_debug_exit_arch` records `epc`; `struct kvm_mips_interrupt` carries CPU and IRQ.

## Control Flow
There is no runtime flow in the header. KVM userspace builds register IDs with macros and passes the structs through generic KVM ioctls. Timer comments define expected sequencing for freezing and resuming CP0 Count through `COUNT_CTL.DC`.

## Dependencies
It includes `<linux/types.h>` and relies on generic KVM register ID constants supplied by consumers through `<linux/kvm.h>`.

## Integration Points
MIPS VMMs, KVM selftests, migration code, register dump tools, and perf/debug tooling consume this ABI.

## Risks
Register ID bit layout is ABI and must not change. Empty structs are still ABI placeholders. Timer state has subtle semantics around frozen time and pending timer interrupts; userspace must sequence count-control changes carefully.

## Test/Build Signals
Signals include successful KVM userspace builds, `KVM_GET_REGS`/`KVM_SET_REGS` round trips, one-reg tests for GP/FPU/MSA registers, and timer migration tests using count-control registers.
