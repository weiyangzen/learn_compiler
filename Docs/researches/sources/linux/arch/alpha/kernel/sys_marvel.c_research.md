# Research: sources/linux/arch/alpha/kernel/sys_marvel.c

## Purpose
Implements Alpha `Marvel/EV7` platform support, centered on IO7 interrupt routing, PCI hose setup, AGP exposure, RTC handling, and SMP call-in adjustments. It is the board-support layer that connects EV7/IO7 topology to generic Alpha subsystems.

## Important APIs/Data Structures
- `struct alpha_machine_vector marvel_ev7_mv`: platform descriptor with EV7, Marvel I/O, AGP, SMP, and PCI hooks.
- IO7 interrupt helpers: `io7_device_interrupt`, `io7_get_irq_ctl`, `io7_enable_irq`, `io7_disable_irq`, `marvel_irq_noop`.
- IO7 redirection/setup: `io7_redirect_one_lsi`, `io7_redirect_one_msi`, `init_one_io7_lsi`, `init_one_io7_msi`, `marvel_init_irq`.
- Platform hooks: `marvel_map_irq`, `marvel_init_pci`, `marvel_init_rtc`, `marvel_smp_callin`.

## Control Flow
Boot selects `marvel_ev7_mv`, then `marvel_init_irq` walks IO7 state and programs LSI/MSI routing for CPUs. `marvel_init_pci` initializes the PCI side and ties into shared PCI setup. Runtime interrupts enter `io7_device_interrupt`, which locates the relevant IO7 control structures, decodes vector state, and forwards Linux IRQs. Secondary CPUs pass through `marvel_smp_callin`, and RTC initialization intentionally uses a local path that only wires the interrupt side.

## Dependencies
- Alpha EV7/Marvel headers and I/O definitions, Linux PCI/IRQ support, and shared Alpha init helpers.
- Shared functions named in the machine vector: `marvel_machine_check`, `marvel_agp_info`, `marvel_init_arch`, `marvel_kill_arch`, `common_swizzle`, `common_init_pci`, and `init_rtc_irq`.
- Platform topology data for IO7 instances and CPU routing.

## Integration Points
- `marvel_ev7_mv` exposes AGP info and SMP call-in hooks beyond the usual IRQ/PCI hooks.
- Generic PCI code uses `marvel_map_irq`; interrupt core uses IO7 enable/disable callbacks.
- Boot/setup code recognizes the vector through `ALIAS_MV(marvel_ev7)`.

## Risks
- IO7 redirection is topology-heavy and CPU-targeted; affinity or MSI mistakes could produce platform-specific interrupt loss.
- `marvel_init_rtc` differs from `common_init_rtc` and only initializes RTC IRQ plumbing, so timekeeping assumptions are easy to misread.
- The file spans MSI, legacy IRQ, AGP, SMP, and PCI setup, making regressions broad in scope.

## Test/Build Signals
- Build-time success requires EV7/Marvel support and AGP symbols.
- Runtime evidence includes booting Marvel hardware, correct MSI/LSI delivery, secondary CPU call-in, and successful PCI/AGP enumeration.
