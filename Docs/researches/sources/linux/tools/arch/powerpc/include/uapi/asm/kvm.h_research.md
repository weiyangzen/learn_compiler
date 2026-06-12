# Research: sources/linux/tools/arch/powerpc/include/uapi/asm/kvm.h

## Purpose
This UAPI header defines the PowerPC-specific KVM userspace ABI. It covers core and special registers, embedded and BookS state, debug controls, interrupt-controller device APIs, TCE/RMA/RTAS/MMU structures, one-reg IDs, CPU characteristic flags, and transactional-memory checkpointed state.

## Important APIs/Data Structures
- `struct kvm_regs` exposes PC, CR, CTR, LR, XER, MSR, SRR, PID, SPRGs, and 32 GPRs.
- `struct kvm_sregs` is a large union covering classic ppc32/ppc64 state and embedded/FSL state with feature masks such as `KVM_SREGS_E_BASE`, `KVM_SREGS_E_ARCH206`, MMU, debug, SPE, and update-special flags.
- `struct kvm_fpu` stores 32 FPRs.
- Debug ABI includes `struct kvm_debug_exit_arch`, `struct kvm_guest_debug_arch`, and `KVM_GUESTDBG_USE_*`.
- VM/device structs include SPAPR TCE creation, RMA allocation, RTAS token args, Book3E TLB params, HTAB streaming, radix MMU config/info, CPU characteristics, XIVE EQs, PV info, SMMU info, and HPT resize.
- Register macros cover XICS/ICP state, many `KVM_REG_PPC_*` one-reg IDs, FP/VMX/VSX register ranges, POWER8/9/10 SPRs, and transactional-memory state under `KVM_REG_PPC_TM`.

## Control Flow
There is no executable control flow in the header. Userspace uses feature masks to decide which portions of `struct kvm_sregs` are valid and uses one-reg IDs or device attributes to drive kernel ioctl dispatch. Comments document important restore behavior: unset feature bits do not update corresponding special registers, and `update_special` opts into restoring registers that may change while a vCPU is stopped.

## Dependencies
It includes `<linux/types.h>` and relies on generic KVM constants from `<linux/kvm.h>` in consuming code.

## Integration Points
PowerPC VMMs, migration tooling, KVM selftests, interrupt controller emulation, and perf/debug tooling consume this ABI. The file connects KVM to SPAPR, MPIC, XICS, XIVE, Book3E, radix MMU, HPT, and transactional memory interfaces.

## Risks
This is a broad userspace ABI; structure padding, feature-bit meaning, and one-reg IDs are stable contracts. Incorrect use of `features` or `update_special` can corrupt migration/restore. Some deprecated fields remain for source compatibility and must not be removed casually.

## Test/Build Signals
Signals include KVM selftests for register get/set, migration restore tests for `kvm_sregs`, SPAPR TCE and interrupt-controller device tests, and successful VMM builds using one-reg IDs across supported PowerPC CPU families.
