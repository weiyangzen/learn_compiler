# Research: sources/linux/drivers/net/ethernet/renesas/rcar_gen4_ptp.h

## Purpose
`rcar_gen4_ptp.h` declares the public interface for the reusable R-Car Gen4 gPTP helper implemented in `rcar_gen4_ptp.c`.

## Important APIs and Data Structures
- The file forward declares opaque `struct rcar_gen4_ptp_private`.
- `rcar_gen4_ptp_alloc()` creates helper state from a platform device and mapped MMIO base.
- `rcar_gen4_ptp_register()` registers and starts the PTP clock using a supplied timer rate.
- `rcar_gen4_ptp_unregister()` stops and unregisters the PTP clock.
- `rcar_gen4_ptp_clock_index()` returns the PHC index or `-1` when unavailable.
- `rcar_gen4_ptp_gettime64()` reads helper time into a `timespec64`.

## Control Flow
The header defines intended call order: allocate, register, query/read while active, and unregister at teardown. The private structure is opaque so consumers cannot directly mutate helper internals.

## Dependencies
Consumers must include or already know the declarations for `struct platform_device`, `void __iomem`, `u32`, and `struct timespec64`. The implementation requires the PTP clock framework, but this header keeps that hidden from callers except through the clock-index API.

## Integration Points
This header is included by `rcar_gen4_ptp.c` and by Gen4 Ethernet consumers such as R-Switch or RTSN code. It is paired with Kconfig symbol `RENESAS_GEN4_PTP`, which may be selected by those drivers.

## Risks
The header does not provide stubs for configurations where the helper is disabled, so consumers must arrange Kconfig dependencies or selects correctly. Because the private type is opaque, lifecycle misuse is only caught at runtime by the implementation's initialized checks. Consumers must not call unregister on an unregistered or failed registration object unless the implementation supports that path.

## Test and Build Signals
Build signals are successful compilation of consumer drivers that include this header and link against exported helper symbols. Runtime signals include allocation/register success, valid PHC index reporting, time reads from consumers, and clean unregister in consumer teardown.
