# Research: sources/linux/arch/x86/include/asm/hpet.h

## Purpose
Declares x86 HPET register offsets, timer-bit definitions, and runtime hooks for enabling HPET, reading counters, handling RTC emulation, and registering RTC-style interrupt callbacks.

## Important APIs/Data Structures
- Exported or inline routines: `is_hpet_enabled`, `hpet_enable`, `hpet_disable`, `hpet_readl`, `force_hpet_resume`, `hpet_mask_rtc_irq_bit`, `hpet_set_rtc_irq_bit`, `hpet_set_periodic_freq`, `hpet_rtc_timer_init`, `hpet_rtc_interrupt`, `hpet_register_irq_handler`, `hpet_unregister_irq_handler`
- Important macros/constants: `_ASM_X86_HPET_H`, `HPET_MMAP_SIZE`, `HPET_ID`, `HPET_PERIOD`, `HPET_CFG`, `HPET_STATUS`, `HPET_COUNTER`, `HPET_Tn_CFG`, `HPET_Tn_CMP`, `HPET_Tn_ROUTE`, `HPET_T0_CFG`, `HPET_T0_CMP` (plus 33 more in the file)

## Control Flow
Platform code probes/enables HPET, reads its MMIO registers, optionally wires an RTC emulation handler, and uses the exported helper set to configure periodic or bit-mask driven behavior.

## Dependencies
- Direct includes: `<linux/msi.h>`, `<linux/interrupt.h>`.
- Build signal from the file itself: approximately 102 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Used by HPET clocksource/clockevent code, resume paths, MSI wiring, and the legacy RTC emulation path built on top of HPET timers.

## Risks
Timer code is timing-critical and firmware-sensitive. Wrong register programming or interrupt routing breaks clocks, wakeups, or RTC emulation.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
