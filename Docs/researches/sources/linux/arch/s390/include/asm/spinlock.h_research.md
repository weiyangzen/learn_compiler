# Research: sources/linux/arch/s390/include/asm/spinlock.h

## Purpose

Implements s390 spinlock fast paths and waiting behavior with lowcore scratch state, barriers, and virtualization-aware polling.

## Important APIs/Data Structures

- Key macros/constants: `__ASM_SPINLOCK_H`, `vcpu_is_preempted`, `arch_spin_relax`, `arch_read_relax(rw)`, `arch_write_relax(rw)`.
- Callable helpers or declarations: `arch_vcpu_is_preempted`, `arch_spin_relax`, `arch_spin_lock_wait`, `arch_spin_trylock_retry`, `arch_spin_lock_setup`, `arch_read_lock_wait`, ....
- Direct dependencies pulled into the interface: `<linux/smp.h>`, `<asm/atomic_ops.h>`, `<asm/barrier.h>`, `<asm/processor.h>`, `<asm/alternative.h>`.

## Control Flow

Most runtime behavior is embedded in inline helpers. Callers enter through small wrappers, the helpers manipulate registers or lowcore-backed state with inline assembly/atomic operations, and the result is returned immediately to a higher-level scheduler, locking, timekeeping, or memory-access path.

## Dependencies

It directly depends on `<linux/smp.h>`, `<asm/atomic_ops.h>`, `<asm/barrier.h>`, `<asm/processor.h>`, `<asm/alternative.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros. Several declarations are tightly coupled to the s390 lowcore layout, so changes in lowcore field names or offsets immediately affect this interface.

## Integration Points

The file is an include-time integration point for the s390 architecture port. Generic kernel code or nearby s390 subsystem code includes it to pick up arch-specific contracts without duplicating constants or structure layouts.

## Risks

Inline assembly introduces register-constraint, fault-restart, and facility-detection risks that are hard to catch without architecture-specific testing. Lowcore-coupled helpers can fail catastrophically if field offsets, atomicity assumptions, or per-CPU addressing rules change.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. Extern declarations imply that link-time failures or missing definitions in the owning subsystem are useful secondary signals. Assembler acceptance of the embedded instruction sequences is also a direct build-time signal for this header. The source itself is 168 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
