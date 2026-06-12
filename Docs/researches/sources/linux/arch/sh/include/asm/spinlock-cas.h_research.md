# Research: sources/linux/arch/sh/include/asm/spinlock-cas.h

## Purpose
Implements SH spinlocks and rwlocks with CAS-based retry loops.

## Important APIs/Data Structures
- Primary callable routines include `arch_spin_lock`, `arch_spin_unlock`, `arch_spin_trylock`, `arch_read_lock`, `arch_read_unlock`, `arch_write_lock`, `arch_write_unlock`, `arch_read_trylock`, ....
- Important macros and constants include `__ASM_SH_SPINLOCK_CAS_H`, `arch_spin_is_locked(x)`.
- Direct include dependencies visible in the file are `<asm/barrier.h>`, `<asm/processor.h>`.

## Control Flow
- The file's executable flow is concentrated in `arch_spin_lock`, `arch_spin_unlock`, `arch_spin_trylock`, `arch_read_lock`, `arch_read_unlock`, `arch_write_lock`, ..., which are the main entry points other SH code reaches.
- The implementation contains retry or iteration constructs, which is typical for atomic-update loops, copy helpers, or scan-style primitives.
- Inline or out-of-line assembly sequences are part of the control path, so register conventions and exception-table annotations matter as much as C structure.

## Dependencies
- Direct include dependencies are `<asm/barrier.h>`, `<asm/processor.h>`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.
- Locking primitives here sit under much of the kernel concurrency stack whenever SH SMP-capable builds are enabled.

## Risks
- Locking bugs can deadlock the kernel or violate memory ordering, especially on SMP-capable SH variants.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `arch_spin_lock`, `arch_spin_unlock`, `arch_spin_trylock`, `arch_read_lock`, `arch_read_unlock`, `arch_write_lock`, ....
- File shape signal: this header is 89 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
