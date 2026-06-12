# Research: sources/linux/arch/loongarch/include/asm/qspinlock.h

## Purpose
Supplies the LoongArch queued spinlock slow-path declarations and architecture-specific atomic interfaces that back the generic qspinlock implementation.

## Important APIs/Data Structures
Key types: `kvm_steal_time`, `qspinlock`. Notable macros/constants: `virt_spin_lock`, `vcpu_is_preempted`. Key entry points: `DECLARE_STATIC_KEY_FALSE`, `DECLARE_PER_CPU`, `cpu_relax`.

## Control Flow
Most control flow is inlined or macro-expanded at use sites through `DECLARE_STATIC_KEY_FALSE`, `DECLARE_PER_CPU`, `cpu_relax`. Behavior changes materially under configuration guards such as `CONFIG_PARAVIRT`.

## Dependencies
Direct dependencies visible in this file include `asm/kvm_para.h`, `linux/jump_label.h`, `asm-generic/qspinlock.h`. Important configuration gates are `CONFIG_PARAVIRT`.

## Integration Points
Integration is mainly through nearby architecture code that includes this header or links this object into the LoongArch kernel image.

## Risks
The file sits close to architecture bring-up and ABI boundaries, so small definition changes can have system-wide effects. Configuration splits increase review risk because some paths are only compiled or exercised under subsets such as `CONFIG_PARAVIRT`.

## Test/Build Signals
There is no standalone test target here; the practical signal is whether dependent translation units compile and whether runtime behavior in the consuming subsystem remains correct.
