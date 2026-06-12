# Research: sources/linux/arch/sparc/kernel/sun4d_irq.c

## Purpose
This file implements interrupt setup and dispatch for Sun4d systems (SS1000/SC2000). It handles both CPU-local interrupts and SBUS-distributed interrupts, programs timer sources, maps device-tree interrupt descriptions into Linux IRQs, and establishes board-to-CPU interrupt routing.

## Important APIs/data structures
- IRQ metadata: `struct sun4d_handler_data { cpuid, real_irq; }`.
- Timer registers: `struct sun4d_timer_regs`.
- Board routing state: `board_to_cpu[32]`, `pil_to_sbus[]`, `sun4d_imsk_lock`.
- Dispatch routines: `sun4d_handler_irq()`, `sun4d_sbus_handler_irq()`.
- IRQ chip ops: `sun4d_mask_irq()`, `sun4d_unmask_irq()`, `sun4d_startup_irq()`, `sun4d_shutdown_irq()`.
- Mapping/build helpers: `_sun4d_build_device_irq()`, `sun4d_build_device_irq()`, `sun4d_build_timer_irq()`, `sun4d_encode_irq()`.
- Init hooks: `sun4d_init_sbi_irq()`, `sun4d_init_timers()`, `sun4d_init_IRQ()`, `sun4d_fixup_trap_table()`, `sun4d_distribute_irqs()`.

## Control flow
- `sun4d_init_IRQ()` disables local interrupts and publishes Sun4d-specific timer/IRQ callbacks into `sparc_config`.
- `sun4d_init_sbi_irq()` scans each `sbi` node, assigns its target CPU, and clears any PROM-left pending interrupts.
- `sun4d_init_timers()` maps bootbus timer registers through a `cpu-unit` node, programs the L10 clock source, requests the timer IRQ, zeroes profile IRQs, and patches the level-14 trap vector for SMP.
- Device IRQ creation walks up the OF tree to identify whether a device sits under `sbi` or `bootbus`, extracts board and slot information, encodes SBUS IRQs with board/level/slot, and allocates a Linux IRQ with associated handler data.
- Runtime interrupt entry `sun4d_handler_irq()` acknowledges the CPU interrupt, optionally handles Sun4d IPI bookkeeping, then dispatches either a local PIL-linked IRQ chain or the SBUS handler.
- `sun4d_sbus_handler_irq()` reads the BW interrupt mask, acquires each SBI, iterates pending slots, and calls `generic_handle_irq()` for every mapped Linux IRQ bucket.

## Dependencies
- Sun4d BW/SBI helpers: `bw_get_intr_mask`, `bw_clear_intr_mask`, `acquire_sbi`, `release_sbi`, `cc_set_imsk*`, `set_sbi_tid`.
- Generic SPARC IRQ bucket infrastructure from `irq.h`.
- Device tree/OpenPROM interfaces and SPARC timer configuration.

## Integration points
- Works with `sun4d_smp.c` for IPI IRQ use, trap-table patching, and SMP interrupt distribution.
- Publishes machine callbacks through `sparc_config`, which are consumed by `time_32.c` and generic IRQ setup paths.
- Consumes IRQ bucket mappings established by broader SPARC IRQ allocation code.

## Risks
- Hardware acknowledgement order matters; the code comments already note potential double-ACK behavior around SBI acquisition.
- OF tree structure assumptions are strict; malformed `board#`, `reg`, or parent-node relationships lead to error paths or halts.
- SMP masking/unmasking manipulates remote CPU interrupt masks under a spinlock, so stale CPU routing or offlining can misdirect IRQs.

## Test/build signals
- Build signal is correct linkage with Sun4d-specific SBI/BW helpers.
- Runtime indicators include successful timer IRQ request, board routing printk output, and correct dispatch of SBUS IRQs without stale-pending floods.
- SMP-specific validation includes a working patched level-14 ticker and IPI IRQ handling when `CONFIG_SMP` is enabled.
