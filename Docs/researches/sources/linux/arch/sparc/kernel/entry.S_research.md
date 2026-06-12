# Research: sources/linux/arch/sparc/kernel/entry.S

## Purpose
Defines low-level SPARC32 trap and IRQ entry points that bridge raw hardware traps into the generic kernel interrupt and exception handlers. It also contains special fast paths for floppy pseudo-DMA and SMP message/timer interrupts.

## Important APIs/Data Structures
- Uses trap-save/restore macros such as `SAVE_ALL` and `RESTORE_ALL`.
- Exports symbols including `arch_kgdb_breakpoint`, `floppy_hardint`, `bad_trap_handler`, `real_irq_entry`, and `linux_trap_ipi15_sun4m`.
- Calls higher-level routines declared in `entry.h` and `kernel.h`, notably `do_hw_interrupt()`, `handler_irq()`, `sparc_floppy_irq()`, and SMP interrupt helpers.

## Control Flow
- `bad_trap_handler` saves full state, reenables traps, and forwards the trap number plus `pt_regs` to `do_hw_interrupt()`.
- `real_irq_entry` saves registers, raises PIL/ET appropriately, calls `handler_irq()`, then restores trap state.
- The floppy fast path consumes FDC bytes directly in assembly, updates shared pseudo-DMA globals, and falls back to `sparc_floppy_irq()` when the transfer finishes or overruns.
- SMP-specific sections distinguish per-CPU timer interrupts from soft IPI messages and dispatch to the relevant SMP helpers.

## Dependencies
- Depends on SPARC32 trap-table conventions, register-window macros, and global symbols declared in local headers.
- Uses platform globals such as `sun4m_irq_percpu`, `doing_pdma`, `pdma_vaddr`, and `auxio_register`.

## Integration Points
- Forms the first software layer after the trap table for SPARC32 interrupts.
- Shares state with `irq_32.c`, `kgdb_32.c`, floppy code, and SMP implementation files.

## Risks
- Assembly paths rely on exact register usage contracts; comments explicitly forbid clobbering some locals in the floppy path.
- Runtime patching of trap-table entries for floppy and SMP means instruction layout changes are risky.
- Any mismatch with `SAVE_ALL`/`RESTORE_ALL` frame expectations breaks all downstream trap consumers.

## Test/Build Signals
- Build signal is successful assembly against the SPARC32 macro environment.
- Runtime signals include correct IRQ dispatch, functioning floppy PDMA, and SMP IPI/timer delivery without unexpected trap recursion.
