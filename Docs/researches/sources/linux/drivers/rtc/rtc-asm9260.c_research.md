# Research: sources/linux/drivers/rtc/rtc-asm9260.c

## Purpose
`rtc-asm9260.c` drives the Alphascale ASM9260 SoC RTC. It reads consolidated time registers, writes individual time/alarm fields, controls alarm masks, and manages the AHB clock for the RTC block.

## Important APIs And Data Structures
- `struct asm9260_rtc_priv` stores device, MMIO base, RTC device, and AHB clock.
- Register definitions cover interrupt location, clock control, consolidated time, individual time counters, calibration, GP registers, and alarm fields.
- `asm9260_rtc_ops` implements read/set time, read/set alarm, and alarm IRQ enable.
- `BM_AMR_OFF` disables all alarm matching.

## Control Flow
Probe allocates state, gets the alarm IRQ, maps MMIO, enables the AHB clock, resets/enables the RTC clock control if needed, clears increment interrupts, disables alarm matching, registers the RTC, and requests a threaded alarm IRQ. Remove disables alarm matching and the clock.

Time reads sample `CTIME0/1/2` and reread if `CTIME1` changes across the read, then decode raw fields. Setting time writes seconds as zero first to avoid rollover during update, writes year/month/day/week/yday/hour/minute, then writes final seconds. Alarm reads/writes use individual alarm registers and `HW_AMR`; enabling an alarm writes zero mask, disabling writes `BM_AMR_OFF`. The IRQ handler checks `HW_CIIR`, clears it, and reports `RTC_AF | RTC_IRQF`.

## Dependencies
- MMIO I/O helpers, clock framework, platform resources, threaded interrupts, OF, and RTC core.
- Hardware must provide an `"ahb"` clock.

## Integration Points
- OF compatible `"alphascale,asm9260-rtc"`.
- Uses `devm_rtc_device_register()` and standard RTC class callbacks.
- Alarm IRQ is requested after RTC registration, using the platform device name.

## Risks
- The IRQ handler reads `HW_CIIR` rather than `HW_ILR`, so correctness depends on this hardware's interrupt-clear semantics.
- The driver writes raw `rtc_time` month/year/yday fields; any mismatch with hardware epoch conventions can surface as shifted dates.
- No range is declared on the RTC device, leaving default core assumptions.
- Clock disable happens only on remove/error after registration; runtime PM is not implemented.

## Test/Build Signals
- Build requires the common clock framework and OF platform support.
- Runtime signals include clock enable failure, RTC registration failure, and IRQ request errors.
- Tests should cover rollover-safe reads, set_time sequencing, alarm mask enable/disable, IRQ clearing, and clock cleanup on probe failure.
