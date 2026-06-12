# Research: sources/linux/drivers/ptp/ptp_clockmatrix.c

## Purpose
`ptp_clockmatrix.c` is the Renesas/IDT ClockMatrix PTP Hardware Clock driver. It loads device firmware/configuration, configures TOD/DPLL channels, exposes each TOD as a PHC, supports time get/set/adjust/phase operations, periodic output, external timestamp polling, and phase pull-in behavior.

## Important APIs/Data Structures
- State comes from `struct idtcm` and `struct idtcm_channel` in `ptp_clockmatrix.h`.
- Register access helpers `idtcm_read()`/`idtcm_write()` use regmap against MFD-provided registers.
- Time conversion helpers translate the device TOD byte layout to/from `timespec64`.
- PHC callbacks include `idtcm_gettime()`, `idtcm_settime()`, `idtcm_adjtime()`, `idtcm_adjphase()`, `idtcm_adjfine()`, `idtcm_enable()`, `idtcm_verify_pin()`, and auxiliary `idtcm_work_handler()`.
- Probe/remove are `idtcm_probe()` and `idtcm_remove()` using a `platform_driver`.

## Control Flow
Probe allocates and initializes `idtcm`, obtains the parent MFD regmap and lock, reads version/product information, sets default masks, optionally loads firmware (`idtcm_load_firmware()`), configures TOD/PLL channels, enables EXTTS channels, registers PTP clocks, and schedules delayed polling as needed. Time reads can trigger TOD snapshots, read primary/secondary TOD registers, and convert bytes to `timespec64`. Set-time paths use firmware-era-specific SCSR or DPLL TOD writes and account for measured write overhead. Adjtime chooses immediate/deprecated paths or phase pull-in depending on delta size and configured mode. Adjfine programs DPLL/manual-reference frequency controls and remembers scaled ppm. EXTTS polling reads TOD status for armed channels and reports `PTP_CLOCK_EXTTS` events.

## Dependencies
The driver depends on the Linux PTP framework, platform devices, firmware loader, regmap, IDT/RSMU MFD parent devices and register headers, delayed work, timekeeping, unaligned helpers, and `ptp_private.h` for freerun-related integration.

## Integration Points
Kconfig symbol `PTP_1588_CLOCK_IDTCM` and the Makefile build `ptp_clockmatrix.o`. The driver is a platform child of an MFD/RSMU device, registers PHCs via `ptp_clock_register()`, reports EXTTS events via `ptp_clock_event()`, and accepts optional firmware through the `firmware` module parameter or default `idtcm.bin`.

## Risks
Register layouts differ by firmware version, making version detection and `IDTCM_FW_REG()` use critical. Firmware loading may reset or reconfigure the whole chip; partial configurations require careful mask handling. Phase pull-in and write-overhead compensation are timing-sensitive. EXTTS is polling-based, so events can be delayed or missed if status handling or single-shot rearming is wrong. Global/channel locking must serialize regmap transactions across PHC callbacks and delayed work.

## Test/Build Signals
Signals include module build with MFD register headers, firmware request success/fallback behavior, version/product logs, registered `/dev/ptpN` devices per channel, successful `testptp` get/set/adjfine/adjphase operations, periodic output enable/disable, EXTTS event delivery, and clean removal canceling delayed work and unregistering all PHCs.
