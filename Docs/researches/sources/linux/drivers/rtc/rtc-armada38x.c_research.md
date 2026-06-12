# Research: sources/linux/drivers/rtc/rtc-armada38x.c

## Purpose
`rtc-armada38x.c` drives RTC blocks on Marvell Armada 38x and Armada 7K/8K SoCs. It handles errata workarounds for register reads/writes, SoC-specific interrupt bridges, alarm support, RTC initialization/reset, and clock offset correction.

## Important APIs And Data Structures
- `struct armada38x_rtc` stores RTC device, RTC and SoC MMIO regions, spinlock, IRQ, initialization state, SoC data, and sampling scratch.
- `struct armada38x_rtc_data` provides SoC callbacks for MBUS timing, register reads, ISR clearing, interrupt unmasking, and alarm index.
- `armada38x_rtc_ops` implements time, alarm, alarm IRQ enable, and offset read/set.
- `rtc_delayed_write()` applies the documented dummy writes and delay after writes.

## Control Flow
Probe allocates private data with 100-sample scratch storage, selects SoC match data, maps `"rtc"` and `"rtc-soc"` resources, requests the alarm IRQ when available, configures wake capability or clears alarm feature, updates MBUS timing, assigns ops/range, and registers the RTC.

Time reads lock and call the SoC-specific read callback. Armada 38x read workaround samples a register up to 100 times and returns the most frequent value. Setting time resets uninitialized hardware if needed, then delayed-writes seconds. Alarm operations choose ALARM1 or ALARM2 depending on SoC data, program absolute seconds and interrupt config, and unmask the bridge when enabled. The IRQ handler clears the SoC ISR, disables alarm interrupts, acknowledges RTC status, adds UF/PF for frequency bits, and reports via `rtc_update_irq()`. Offset code converts between core ppb units and Armada correction register modes.

## Dependencies
- MMIO, spinlocks, delay APIs, OF match data, platform resources, and RTC core.
- SoC-specific register layouts for Armada 380 and Armada 8K.
- PM sleep wake IRQ support.

## Integration Points
- OF compatibles `"marvell,armada-380-rtc"` and `"marvell,armada-8k-rtc"`.
- Uses two named resources: `"rtc"` for the RTC block and `"rtc-soc"` for interrupt/timing bridge registers.
- Exposes generic RTC offset correction through `.read_offset` and `.set_offset`.

## Risks
- Hardware errata workarounds are central; removing dummy writes, delays, or majority-sample reads can produce lost writes or unstable reads.
- Initialization reset only occurs on first set_time and if test bits indicate an uninitialized macro.
- Offset conversion is non-linear and clamps input; edge values need careful validation.
- If no IRQ is available alarms are disabled at feature level, changing user-visible capabilities.

## Test/Build Signals
- Build requires OF/platform RTC support.
- Runtime signals include `"Interrupt not available"` and RTC debug output for IRQs.
- Tests should cover both compatibles, alarm IRQ on ALARM1/ALARM2, register timing after resume, offset read/set near clamp limits, and unstable read workaround behavior.
