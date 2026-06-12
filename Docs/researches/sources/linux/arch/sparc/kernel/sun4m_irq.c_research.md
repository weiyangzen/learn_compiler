# Research: sources/linux/arch/sparc/kernel/sun4m_irq.c

## Purpose
This file implements interrupt and timer support for Sun4m systems. It defines interrupt-mask encoding for onboard/SBUS/VME sources, maps OF interrupt levels to Linux IRQs, manages per-CPU and global interrupt mask registers, handles NMI reporting, and initializes L10/L14 timers.

## Important APIs/data structures
- Register mappings: `sun4m_irq_percpu[]`, `sun4m_irq_global`, `timers_percpu[]`, `timers_global`.
- IRQ metadata: `struct sun4m_handler_data { percpu, mask; }`.
- Static mask table: `sun4m_imask[0x50]`.
- IRQ chip methods: `sun4m_mask_irq()`, `sun4m_unmask_irq()`, `sun4m_startup_irq()`, `sun4m_shutdown_irq()`.
- Builders and timer helpers: `sun4m_build_device_irq()`, `sun4m_clear_clock_irq()`, `sun4m_unmask_profile_irq()`, `sun4m_clear_profile_irq()`, `sun4m_load_profile_irq()`, `sun4m_init_timers()`, `sun4m_init_IRQ()`.
- Fault path: `sun4m_nmi(struct pt_regs *regs)`.

## Control flow
- `sun4m_init_IRQ()` discovers interrupt-register addresses from the OF `interrupt` node, maps per-CPU and global interrupt controllers, masks everything left by firmware, and publishes machine callbacks through `sparc_config`.
- `sun4m_build_device_irq()` validates the OF-level IRQ value, allocates a Linux IRQ, creates per-IRQ handler metadata, and installs a level-triggered irqchip.
- Startup/unmask links the IRQ into the SPARC bucket infrastructure and clears the relevant mask bit; shutdown/mask does the reverse.
- `sun4m_init_timers()` locates the `counter` node, maps per-CPU and global timer registers, configures the L10 clock source and L14 profile/tick behavior, requests the timer IRQ, disables per-CPU timers initially, and patches the level-14 trap vector for SMP if needed.
- `sun4m_nmi()` dumps asynchronous error state and halts via PROM on unrecoverable NMI conditions.

## Dependencies
- SPARC OF/OpenPROM and SBUS MMIO accessors.
- Generic IRQ core plus SPARC-specific `irq_link`, `irq_unlink`, and `irq_alloc`.
- Timer-facing `sparc_config` callbacks consumed by `time_32.c`.

## Integration points
- Works with `sun4m_smp.c` for profile IPIs and SMP-specific use of level-14 timers.
- Supplies the `timer_interrupt` IRQ requested from the common 32-bit time code.
- Trap-table patching relies on symbols from the SPARC trap/entry code such as `sparc_ttable` and `lvl14_save`.

## Risks
- The static interrupt-mask table is the semantic core of the implementation; wrong entries would silently misroute devices.
- Uses raw physical addresses from firmware properties for controller/timer mappings, so OF data must be trustworthy.
- NMI handling is intentionally fatal and assumes the reported asynchronous error registers are readable in the current hardware state.

## Test/build signals
- Runtime signals include successful timer IRQ registration, working device IRQ delivery, and proper L14 profile handling on SMP.
- Build-time coupling to Sun4m-only definitions is strong.
- Absence of spurious NMI halts and correct `/proc/interrupts` activity are practical verification signals.
