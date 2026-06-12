# Research: sources/linux/arch/mips/include/asm/kvm_host.h

## Purpose
This header defines MIPS architecture-specific constants, types, and low-level interfaces. It is a central virtualization contract for MIPS KVM state and exit handling.

## Important APIs/Data Structures
Key structs include `struct kvm_vm_stat`, `struct kvm_vm_stat_generic`, `struct kvm_vcpu_stat`, `struct kvm_vcpu_stat_generic`, `struct kvm_arch_memory_slot`, `struct ipi_state`. Notable enums include `enum emulation_result`, `enum hrtimer_restart`. Important unions include `union mips_instruction`. Exported entry points include `kvm_is_error_hva()`, `_kvm_atomic_set_c0_guest_reg()`, `_kvm_atomic_clear_c0_guest_reg()`, `_kvm_atomic_change_c0_guest_reg()`, `kvm_mips_guest_can_have_fpu()`, `kvm_mips_guest_has_fpu()`, `kvm_mips_guest_can_have_msa()`, `kvm_mips_guest_has_msa()`. The macro surface is anchored by `MIPS_CP0_32`, `MIPS_CP0_64`, `KVM_REG_MIPS_CP0_INDEX`, `KVM_REG_MIPS_CP0_ENTRYLO0`, `KVM_REG_MIPS_CP0_ENTRYLO1`, `KVM_REG_MIPS_CP0_CONTEXT`, `KVM_REG_MIPS_CP0_CONTEXTCONFIG`, `KVM_REG_MIPS_CP0_USERLOCAL`, `KVM_REG_MIPS_CP0_XCONTEXTCONFIG`, `KVM_REG_MIPS_CP0_PAGEMASK`.

## Control Flow
Runtime behavior is mostly expressed through small inline helpers such as `kvm_is_error_hva()`, `_kvm_atomic_set_c0_guest_reg()`, `_kvm_atomic_clear_c0_guest_reg()`, `_kvm_atomic_change_c0_guest_reg()`, `kvm_mips_guest_can_have_fpu()`, `kvm_mips_guest_has_fpu()`. These helpers select between hardware paths, barriers, register accesses, or feature-dependent cases using direct conditionals rather than a large state machine.

## Dependencies
Direct dependencies are `linux/cpumask.h`, `linux/mutex.h`, `linux/hrtimer.h`, `linux/interrupt.h`, `linux/types.h`, `linux/kvm.h`, `linux/kvm_types.h`, `linux/threads.h`, `linux/spinlock.h`, `asm/asm.h`. Compile-time variation is controlled by `CONFIG_CPU_LOONGSON64`, `CONFIG_KVM_MIPS_DEBUG_COP0_COUNTERS`, `CONFIG_SEL`, `CONFIG_64BIT`.

## Integration Points
The MIPS KVM implementation treats this header as a primary contract for VCPU state, CP0 register numbering, and exit behavior.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Inline low-level helpers can spread ordering or hazard bugs across every caller if a barrier, cache, or status-register rule is wrong. Configuration-gated sections increase the chance that uncommon MIPS builds drift without regular compile coverage.

## Test/Build Signals
The header is 897 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions. Meaningful coverage requires the matching MIPS configuration options to be enabled, not just generic builds.
