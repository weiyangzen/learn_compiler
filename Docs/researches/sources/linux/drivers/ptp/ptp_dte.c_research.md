# Research: sources/linux/drivers/ptp/ptp_dte.c

## Purpose
`ptp_dte.c` is the Broadcom Digital Timing Engine PTP clock driver. It exposes a memory-mapped numerically controlled oscillator (NCO) as a PHC and supports frequency adjustment, time adjustment, get/set time, and suspend/resume state restore.

## Important APIs/Data Structures
- Register definitions describe NCO low time, time, overflow, and increment registers plus masks/shifts for the NCO timestamp format.
- `struct ptp_dte` stores mapped registers, registered PHC, spinlock, overflow tracking, and saved register values for PM restore.
- PHC callbacks are `ptp_dte_adjfine()`, `ptp_dte_adjtime()`, `ptp_dte_gettime()`, `ptp_dte_settime()`, and `ptp_dte_enable()`.
- Platform entry points include `ptp_dte_probe()`, `ptp_dte_remove()`, `ptp_dte_suspend()`, and `ptp_dte_resume()`.

## Control Flow
Low-level helpers write/read the split NCO nanosecond value and combine overflow state with the timestamp. Frequency adjustment converts scaled ppm to ppb, calculates the NCO increment with `DTE_PPB_ADJ()`, and writes a signed increment offset from the default. Adjtime adds a delta to the current NCO value. Gettime reads with overflow handling and converts nanoseconds to `timespec64`; settime converts `timespec64` to nanoseconds and writes the NCO. Probe maps MMIO, initializes locks/caps, sets default increment, registers the PHC, and stores state. Suspend saves key registers; resume restores them.

## Dependencies
The driver depends on platform device/OF matching, MMIO mapping, PTP clock kernel API, spinlocks, PM sleep support, and Broadcom architecture compatibility selected by Kconfig.

## Integration Points
Kconfig symbol `PTP_1588_CLOCK_DTE` builds `ptp_dte.o`. Device tree compatible `brcm,ptp-dte` binds the platform driver. The PHC integrates with standard `/dev/ptpN` userspace and kernel PTP APIs.

## Risks
The NCO wraps at a hardware-specific width; overflow tracking must be correct across reads and suspend/resume. Frequency adjustment arithmetic uses absolute ppb and sign handling that must stay in range. `enable()` is unsupported, so EXTTS/PEROUT/PPS requests are not available. PM restore must replay registers in a safe order to avoid time discontinuity beyond expected suspend behavior.

## Test/Build Signals
Signals include OF probe success, PHC registration, stable monotonic reads across NCO wraps, settime/adjtime correctness, adjfine sign/range behavior, and suspend/resume retaining or predictably restoring the NCO state.
