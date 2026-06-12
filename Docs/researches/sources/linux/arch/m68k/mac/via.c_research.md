# Research: sources/linux/arch/m68k/mac/via.c

## Purpose
This file drives the 6522 VIA/RBV interrupt, timer, NuBus, cache-flush, and RTC-adjacent hardware glue used across most m68k Macintosh systems that are not IIfx-only OSS configurations.

## Important APIs/Data Structures
Key globals are `via1`, `via2`, `rbv_present`, exported `via_alt_mapping`, and the `nubus_disabled` mask used to emulate per-slot masking on hardware that lacks it. Public APIs include `via_init()`, `via_register_interrupts()`, `via_irq_enable()`, `via_irq_disable()`, `via_nubus_irq_startup()`, `via_nubus_irq_shutdown()`, `via1_irq()`, `via_l2_flush()`, `via1_set_head()`, `via2_scsi_drq_pending()`, and `via_init_clock()`. Private helpers include `via_nubus_init()`, `via2_irq()`, `via_nubus_irq()`, and the clocksource reader `mac_read_clk()`.

## Control Flow
`via_init()` maps VIA1 and either VIA2 or RBV depending on `macintosh_config`, configures register aliases, disables all interrupt sources, resets timers, sets RTC pin direction for VIA-backed ADB variants, optionally enables alternate A/UX-style mapping, initializes VIA2/RBV state, and prepares NuBus handling. `via_register_interrupts()` installs `via1_irq()` on autovector level 1 (and also 6 under alternate mapping), `via2_irq()` on level 2, and the secondary `via_nubus_irq()` dispatcher on the synthetic NuBus IRQ. `via1_irq()` and `via2_irq()` scan active IFR/IER bits, acknowledge them, and hand child IRQs upward. `via_nubus_irq()` then translates active slot lines into `IRQ_NUBUS_9` through `IRQ_NUBUS_F`, rechecking CA1 until the umbrella interrupt clears. The timer path uses VIA1 timer 1 both as a periodic tick source and as a registered clocksource via `mac_read_clk()`.

## Dependencies
Dependencies include Mac model classification, VIA/RBV register definitions, the OSS/PSC split chosen elsewhere, generic clocksource APIs, and Mac IRQ numbering. It also relies on controller-specific electrical assumptions documented in the long NuBus masking comment.

## Integration Points
`config.c` calls `via_init()` and `via_init_clock()`, `macints.c` treats VIA as the default top-level controller on non-OSS machines, `misc.c` uses VIA1 for RTC/PRAM transactions, and device drivers rely on exported helpers like `via1_set_head()` and `via2_scsi_drq_pending()`.

## Risks
This file contains a large amount of model-specific behavior and hardware folklore. NuBus masking on classic VIA hardware is explicitly a workaround for electrical limitations, so regressions there can cause lost or stuck slot interrupts. Alternate mapping changes autovector priorities and must stay aligned with `macints.c` expectations. The clocksource code intentionally sacrifices byte-level accuracy to avoid slow register races, so timing behavior is approximate by design.

## Test/Build Signals
Build signals include successful export of `via_alt_mapping`, `via1_set_head`, and `via2_scsi_drq_pending`, plus clocksource registration support. Runtime signals are clean VIA/RBV detection, correct slot/NuBus interrupt behavior, working timer ticks, and functional RTC/PRAM access through VIA-backed machines.
