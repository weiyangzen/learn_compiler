# Research: sources/linux/drivers/net/ethernet/renesas/rcar_gen4_ptp.c

## Purpose
`rcar_gen4_ptp.c` is a reusable R-Car Gen4 gPTP clock helper. It allocates per-device PTP state around a caller-provided MMIO base, registers a PTP hardware clock, implements time read/write and frequency/time adjustment, and exports helper symbols for R-Switch, RTSN, or other Gen4 Ethernet drivers.

## Important APIs and Data Structures
- `struct rcar_gen4_ptp_private` stores MMIO address, PTP clock handle, `ptp_clock_info`, spinlock, default addend, and initialization state.
- Exported APIs are `rcar_gen4_ptp_alloc()`, `rcar_gen4_ptp_register()`, `rcar_gen4_ptp_unregister()`, `rcar_gen4_ptp_clock_index()`, and `rcar_gen4_ptp_gettime64()`.
- `rcar_gen4_ptp_info` provides PTP operations: `adjfine`, `adjtime`, `gettime64`, `settime64`, and unsupported `enable`.
- Register offsets such as `PTPTIVC0_REG`, `PTPTOVC*`, and `PTPGPTPTM*` define the helper's MMIO contract.

## Control Flow
Callers first allocate state with `rcar_gen4_ptp_alloc(pdev, addr)`, which devm-allocates the private structure, copies the static PTP ops template, and stores the MMIO base. `rcar_gen4_ptp_register()` initializes the spinlock, calculates the timer increment from the supplied rate, writes it to `PTPTIVC0`, registers the PHC, enables the timer, and marks the instance initialized. PTP reads lock and read nanoseconds plus low/high seconds registers. PTP writes stop or reset timer operation, zero offset registers, enable offset loading, and then write high seconds, low seconds, and nanoseconds. `adjtime()` composes read plus write under one lock. `adjfine()` adjusts the default addend by scaled ppm and writes the new increment.

Unregister writes the timer-disable control register and unregisters the PTP clock. Clock index and gettime helpers return safe values or no-op behavior when the instance has not been initialized.

## Dependencies
The file depends on Linux platform-device, PTP clock, MMIO, spinlock, time conversion, allocation, and module APIs. It includes `rcar_gen4_ptp.h` for exported declarations. It has no standalone platform driver and relies on another Ethernet driver to provide a mapped register base and a correct input rate.

## Integration Points
Other Renesas Ethernet drivers select/build `CONFIG_RENESAS_GEN4_PTP`, allocate this helper from their probe path, register it when hardware clocks are ready, expose `rcar_gen4_ptp_clock_index()` through ethtool timestamp info, and use `rcar_gen4_ptp_gettime64()` for timestamp conversion. The exported GPL symbols are the module boundary.

## Risks
The rate-to-increment calculation assumes the passed rate is valid and nonzero. `adjfine()` writes the addend without taking the helper spinlock, unlike get/set/adjtime, which may be a concurrency consideration if called in parallel with time updates. `rcar_gen4_ptp_unregister()` does not clear `initialized`, so external callers should avoid post-unregister helper calls. The helper registers the PTP clock with a `NULL` parent device, which may affect device association in userspace. Time-setting register sequencing is hardware-specific and sensitive to ordering.

## Test and Build Signals
Build signals include successful compilation when `CONFIG_RENESAS_GEN4_PTP` is enabled directly or selected by R-Switch/RTSN. Runtime signals include successful helper allocation by a consumer driver, PHC registration, nonnegative clock index after register, PTP read/set/adjust operations, stable time increments matching the provided rate, and clean unregister without PTP core warnings.
