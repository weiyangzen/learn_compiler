# Research: sources/linux/drivers/media/platform/rockchip/rkcif/rkcif-capture-mipi.h

## Purpose
This header exposes the MIPI capture module contract for the shared Rockchip CIF platform driver.

## Important APIs/data structures
It declares the RK3568 MIPI match data object `rkcif_rk3568_vicap_mipi_match_data` and the three module entry points `rkcif_mipi_register()`, `rkcif_mipi_unregister()`, and `rkcif_mipi_isr()`.

## Control flow
There is no executable control flow in the header. The declarations let `rkcif-dev.c` register MIPI media entities after DVP registration, unregister them on teardown, and forward the shared platform IRQ to the MIPI ISR.

## Dependencies
It includes `rkcif-common.h`, which supplies `struct rkcif_device`, `struct rkcif_mipi_match_data`, and related media/V4L2 types needed by the declarations.

## Integration points
`rkcif-dev.c` includes this file for match-table construction and ISR registration flow. `rkcif-capture-mipi.c` is the implementation unit that must be linked with users of this header.

## Risks
The header assumes the MIPI implementation is always built with the core CIF driver. Missing object linkage would produce unresolved symbols for the exported match data or functions. There are no compile-time guards for SoC support variants.

## Test/build signals
Successful compilation and linking of the CIF driver should resolve the declared match data and functions. Runtime probe on `rockchip,rk3568-vicap` exercises the match data path.
