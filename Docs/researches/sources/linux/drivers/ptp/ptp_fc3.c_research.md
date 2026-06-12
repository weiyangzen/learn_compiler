# Research: sources/linux/drivers/ptp/ptp_fc3.c

## Purpose
`ptp_fc3.c` is the Renesas/IDT FemtoClock3 Wireless PTP driver. It configures the chip through an MFD regmap, maintains a software timecounter synchronized with hardware subcounters/TDC measurements, and exposes PHC get/set/adjust/frequency/phase operations.

## Important APIs/Data Structures
- Private state is `struct idtfc3` from `ptp_fc3.h` with regmap, hardware parameters, TDC/APLL/FOD values, low-pass filter mode, software nanoseconds, subcounter state, and write-overhead calibration.
- Time/TDC helpers include `ns2counters()`, `tdc_meas2offset()`, `tdc_offset2phase()`, `get_tdc_meas()`, `idtfc3_timecounter_update()`, and `idtfc3_timecounter_read()`.
- PHC callbacks include `idtfc3_gettime()`, `idtfc3_settime()`, `idtfc3_adjtime()`, `idtfc3_adjphase()`, `idtfc3_adjfine()`, `idtfc3_enable()`, and auxiliary `idtfc3_aux_work()`.
- Probe/remove are `idtfc3_probe()` and `idtfc3_remove()`.

## Control Flow
Probe obtains parent MFD/regmap/lock state, checks device compatibility, loads firmware if needed, reads hardware parameters, calibrates TDC/filter/timecounter state, enables PTP operation, registers one PHC, and starts auxiliary polling. Gettime updates/reads the software timecounter from hardware subcounter state. Settime writes the desired subcounter/NTP-like state with overhead compensation. Adjtime updates the timecounter by delta; adjphase uses TDC phase controls; adjfine adjusts FOD/frequency controls. Auxiliary work continuously samples TDC measurements and updates the timecounter/phase correction loop.

## Dependencies
The driver depends on the PTP framework, platform driver model, firmware loader, regmap/MFD FC3 register definitions, delayed auxiliary work from the PTP core, ktime/timekeeping helpers, and the private `ptp_fc3.h` state.

## Integration Points
Kconfig symbol `PTP_1588_CLOCK_FC3W` and Makefile object `ptp_fc3.o` build this module. It is a platform child of a Renesas MFD device, registers a PHC with `ptp_clock_register()`, and uses the `firmware` module parameter or default `idtfc3.bin` for configuration.

## Risks
The PHC depends on calibration of TDC offset sign, APLL frequency, FOD, sync count, and write overhead; bad calibration corrupts time conversion. The software timecounter must stay synchronized with hardware counters and auxiliary work cadence. Firmware loading and compatibility checks are required before register programming. `enable()` does not provide rich pin/event support, so userspace should not expect EXTTS/PEROUT features unless implemented later.

## Test/Build Signals
Signals include successful platform probe, firmware load or default configuration, device ID compatibility logs, PHC registration, working get/set/adjtime/adjfine/adjphase via PTP tools, auxiliary worker activity without TDC FIFO overruns, and clean unregister on remove.
