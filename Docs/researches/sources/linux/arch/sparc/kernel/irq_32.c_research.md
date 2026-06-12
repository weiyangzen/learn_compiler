# Research: sources/linux/arch/sparc/kernel/irq_32.c

## Purpose
Implements the core SPARC32 IRQ dispatch layer. It provides local interrupt enable/disable primitives, allocates virtual IRQs, chains handlers by PIL, supports the special floppy fast-interrupt hook, and selects the platform-specific IRQ backend at boot.

## Important APIs/Data Structures
- Global `sparc_config` stores platform-specific IRQ/timer callbacks.
- `irq_table[]` holds allocated virtual IRQ descriptors; `irq_map[]` links PIL values to bucket chains.
- Exported low-level primitives are `arch_local_irq_save()`, `arch_local_irq_enable()`, and `arch_local_irq_restore()`.
- IRQ management functions include `irq_alloc()`, `irq_link()`, `irq_unlink()`, `handler_irq()`, `sparc_floppy_request_irq()`, `sparc_floppy_irq()`, and `init_IRQ()`.

## Control Flow
- Local IRQ primitives manipulate `%psr` PIL bits directly.
- `irq_alloc()` finds or creates a virtual IRQ slot keyed by `(real_irq, pil)`.
- `irq_link()` and `irq_unlink()` splice the virtual IRQ bucket into the per-PIL chain in `irq_map[]`.
- `handler_irq()` enters IRQ context, walks the bucket chain for the incoming PIL, and calls `generic_handle_irq()` for each mapped virtual IRQ.
- `sparc_floppy_request_irq()` installs a special trap-table path for the floppy fast interrupt and flushes caches so the patched trap instructions take effect.
- `init_IRQ()` selects `sun4m`, `sun4d`, or `leon` backend initialization based on `sparc_cpu_model`.

## Dependencies
- Uses generic IRQ core APIs, cache flush helpers, trap-table symbols from local assembly, and platform helpers such as `pcic_probe()` and `leon_init_IRQ()`.
- Cooperates closely with `entry.S` and `irq.h`.

## Integration Points
- Main SPARC32 software IRQ dispatcher under the assembly entry path.
- Floppy fast interrupt path integrates directly with trap-table patching and shared globals consumed by `entry.S`.

## Risks
- Virtual IRQ bookkeeping is fixed-size (`NR_IRQS`) and reports hard failure when exhausted.
- PIL chaining assumes correct link/unlink discipline; stale links would misdispatch interrupts.
- Trap-table patching for floppy is architecture-sensitive and global.

## Test/Build Signals
- Build signal is successful compilation plus exported local IRQ symbols.
- Runtime signals include `/proc/interrupts` accounting, correct platform IRQ initialization, and working floppy fast interrupts when enabled.
