# Research: sources/linux/drivers/net/ethernet/cavium/common/cavium_ptp.h

## Purpose
This header defines the shared Cavium PTP clock state and the consumer-facing helpers used by Cavium network drivers to obtain a PTP clock, release it, convert hardware timestamps to nanoseconds, and retrieve the PHC index.

## Important APIs/Data Structures
- `struct cavium_ptp` contains the PCI handle, spinlock, cyclecounter, timecounter, MMIO base, clock rate, PTP clock info, and registered PTP clock pointer.
- `cavium_ptp_get()` and `cavium_ptp_put()` are declared when `CONFIG_CAVIUM_PTP` is reachable.
- `cavium_ptp_tstamp2time()` converts a raw hardware timestamp with `timecounter_cyc2time()` under the PTP spinlock.
- `cavium_ptp_clock_index()` returns the kernel PTP clock index.
- Stub implementations return `-ENODEV`, zero, or `-1` when PTP support is not reachable.

## Control Flow
- Consumers call `cavium_ptp_get()` to acquire the shared PTP object, use conversion/index helpers while holding no external PTP lock, and release the object with `cavium_ptp_put()`.
- Compile-time `IS_REACHABLE(CONFIG_CAVIUM_PTP)` selects between real declarations and local stubs.

## Dependencies
- Kernel PTP clock headers and timecounter helpers.
- `struct pci_dev` is used by the state structure through the implementation side.
- Correct lock serialization depends on the `spin_lock` embedded in `struct cavium_ptp`.

## Integration Points
- Thunder and LiquidIO timestamp paths can include this header without forcing a hard build dependency on the PTP object.
- The inline stubs let optional timestamping code compile when `CONFIG_CAVIUM_PTP` is disabled or unavailable.

## Risks
- Callers must handle `ERR_PTR()` returns from `cavium_ptp_get()` and negative clock indexes from the stub.
- `cavium_ptp_tstamp2time()` assumes a valid non-null `struct cavium_ptp *` in the reachable case; callers need to guard acquisition failures before converting timestamps.
- Consumers must pair real `cavium_ptp_get()` references with `cavium_ptp_put()`.

## Test/Build Signals
- Header users should compile with `CONFIG_CAVIUM_PTP=y`, `m`, and `n`.
- Runtime timestamp users should verify successful PHC index retrieval and sensible conversions from raw hardware timestamps when PTP is present.
