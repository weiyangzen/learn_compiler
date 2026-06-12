# Research: sources/linux/drivers/net/ethernet/cavium/common/cavium_ptp.c

## Purpose
This file implements a PCI Precision Time Protocol clock driver for the Cavium PTP coprocessor. It registers a kernel `ptp_clock`, maps the PTP hardware BAR, maintains timecounter/cyclecounter state, exposes frequency and time adjustment callbacks, and exports lookup helpers for other Cavium network drivers.

## Important APIs/Data Structures
- `struct cavium_ptp` holds the PCI device, MMIO base, spinlock, `cyclecounter`, `timecounter`, `ptp_clock_info`, registered `ptp_clock`, and detected clock rate.
- `cavium_ptp_get()` and `cavium_ptp_put()` are exported for consumers that need the shared PTP device.
- `cavium_ptp_adjfine()`, `cavium_ptp_adjtime()`, `cavium_ptp_gettime()`, `cavium_ptp_settime()`, and `cavium_ptp_enable()` implement the PTP clock operations.
- Register macros cover PTP clock enable, high/low clock registers, compensation register, and reset-device boot clock-rate discovery.

## Control Flow
- `cavium_ptp_probe()` allocates state, enables the PCI device, maps BAR 0, initializes cyclecounter/timecounter state, discovers the coprocessor clock rate through the reset device, enables the PTP clock, writes the compensation value, registers the PTP clock, and stores driver data.
- On probe failure, the driver stores an `ERR_PTR(err)` in PCI drvdata and returns success so later `cavium_ptp_get()` callers can distinguish deferred probing from failed initialization.
- `cavium_ptp_get()` locates the PTP PCI device, returns drvdata if ready, returns `-EPROBE_DEFER` if the device exists but drvdata is unset, and drops the PCI reference on error.
- `cavium_ptp_remove()` unregisters the PTP clock and clears the hardware enable bit.

## Dependencies
- Linux PCI managed resource APIs, BAR mapping, and PCI device lookup.
- PTP clock framework APIs and timecounter/cyclecounter helpers.
- `readq()`/`writeq()` MMIO access and spinlocks for serialized counter/register access.
- Cavium vendor/device/subsystem IDs encoded in this file.

## Integration Points
- Other Cavium networking code can call `cavium_ptp_get()` and translate hardware timestamps through the inline helpers in `cavium_ptp.h`.
- The registered PTP clock exposes standard kernel PHC operations to userspace tools through the PTP subsystem.
- The reset PCI function is used as a clock-rate source via `ptp_cavium_clock_get()`.

## Risks
- The compensation math uses 64-bit fixed-point arithmetic; incorrect clock-rate detection directly skews all timestamps.
- `cavium_ptp_get()` transfers a PCI device reference that must be released with `cavium_ptp_put()`.
- The intentional probe-error drvdata behavior is unusual and must remain aligned with consumers that rely on `-EPROBE_DEFER` versus permanent errors.
- All timecounter and hardware compensation updates are spinlock-protected; bypassing that lock risks inconsistent timestamp conversion.

## Test/Build Signals
- Build coverage requires `CONFIG_CAVIUM_PTP` with PCI and PTP clock framework enabled.
- Probe logs and `/dev/ptp*` registration show successful BAR mapping and PTP clock registration.
- Runtime signals include successful `gettime`, `settime`, `adjtime`, and `adjfine` operations plus valid exported lookup behavior for network timestamp users.
