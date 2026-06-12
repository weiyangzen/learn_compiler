# Research: sources/linux/arch/arm/mach-omap1/ocpi.c

## Purpose
Minimal OMAP16xx OCPI/OCP-interconnect helper module. It enables the OCPI bridge clock, relaxes OCPI protection/security registers, and exposes a helper for consumers that need device access over that bus.

## Important APIs/Data Structures
- `ocpi_enable()`: exported helper that clears access restrictions for OHCI/OCPI users.
- `ocpi_ck`: cached clock handle for `"l3_ocpi_ck"`.
- Module init/exit hooks `omap_ocpi_init()` and `omap_ocpi_exit()`.

## Control Flow
- On module init, the code rejects non-16xx CPUs, gets and enables `l3_ocpi_ck`, calls `ocpi_enable()`, and logs that the driver loaded.
- `ocpi_enable()` clears low protection/security bytes in `OCPI_PROT` and `OCPI_SEC`.
- Module exit disables and releases the clock but leaves a comment that deeper OCPI disable logic is still missing.

## Dependencies
- Depends on `hardware.h`, `common.h`, and the OMAP1 clock infrastructure.
- Uses generic module and clock frameworks rather than static platform-device registration.

## Integration Points
- The clock name resolved here is defined in `clock_data.c`.
- `common.h` exposes `ocpi_enable()` conditionally so other OMAP16xx code can call it without directly depending on the module file.

## Risks
- The implementation is intentionally minimal and does not fully reverse state on module unload.
- It directly clears access-control bytes with little policy granularity, assuming that broad enablement is correct for supported boards.

## Test/Build Signals
- Build signal is successful `module_init`/`module_exit` compilation on OMAP16xx-enabled builds.
- Runtime signals include the load banner and correct operation of OCPI-dependent peripherals such as OHCI paths that require the bridge clock and permissions.
