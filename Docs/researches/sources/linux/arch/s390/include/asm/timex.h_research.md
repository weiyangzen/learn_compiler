# Research: sources/linux/arch/s390/include/asm/timex.h

## Purpose

Exposes s390 time-of-day clock helpers, clock-comparator operations, and conversion utilities used by generic timekeeping.

## Important APIs/Data Structures

- Primary data structures: `union tod_clock`, `struct ptff_qto`, `struct ptff_qui`, `struct addrtype`.
- Key macros/constants: `_ASM_S390_TIMEX_H`, `TOD_UNIX_EPOCH`, `PTFF_QAF`, `PTFF_QTO`, `PTFF_QSI`, `PTFF_QPT`, `PTFF_QUI`, `PTFF_ATO`, ....
- Callable helpers or declarations: `clock_comparator_work`, `time_early_init`, `get_phys_clock`, `init_cpu_timer`.
- Direct dependencies pulled into the interface: `<linux/preempt.h>`, `<linux/time64.h>`, `<asm/lowcore.h>`, `<asm/machine.h>`, `<asm/asm.h>`.

## Control Flow

Most runtime behavior is embedded in inline helpers. Callers enter through small wrappers, the helpers manipulate registers or lowcore-backed state with inline assembly/atomic operations, and the result is returned immediately to a higher-level scheduler, locking, timekeeping, or memory-access path.

## Dependencies

It directly depends on `<linux/preempt.h>`, `<linux/time64.h>`, `<asm/lowcore.h>`, `<asm/machine.h>`, `<asm/asm.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros. Several declarations are tightly coupled to the s390 lowcore layout, so changes in lowcore field names or offsets immediately affect this interface.

## Integration Points

The file is an include-time integration point for the s390 architecture port. Generic kernel code or nearby s390 subsystem code includes it to pick up arch-specific contracts without duplicating constants or structure layouts.

## Risks

Packed structs and bitfields make layout drift a primary risk; even small source edits can silently change hardware-visible or ABI-visible offsets. Inline assembly introduces register-constraint, fault-restart, and facility-detection risks that are hard to catch without architecture-specific testing. Lowcore-coupled helpers can fail catastrophically if field offsets, atomicity assumptions, or per-CPU addressing rules change.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. Extern declarations imply that link-time failures or missing definitions in the owning subsystem are useful secondary signals. Assembler acceptance of the embedded instruction sequences is also a direct build-time signal for this header. The source itself is 289 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
