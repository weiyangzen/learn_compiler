# Research: sources/linux/drivers/usb/dwc3/dwc3-octeon.c

## Purpose
`dwc3-octeon.c` is the Cavium/Marvell Octeon III DWC3 UCTL glue driver. It programs the 64-bit UCTL wrapper for clocks, resets, reference clocks, PHY power, host power-control GPIO routing, endian mode, and host-only operation before populating the DWC3 child.

## Important APIs/data structures
`struct dwc3_octeon` stores the device and UCTL MMIO base. `dwc3_octeon_setup()` performs the documented wrapper initialization sequence. `dwc3_octeon_get_divider()` selects a controller clock divider from `octeon_get_io_clock_rate()`. `dwc3_octeon_set_endian_mode()` updates DMA/CSR endian fields. `dwc3_octeon_phy_reset()` releases PHY reset. Octeon-specific read/write and GPIO mux helpers use Cavium CSR APIs when `CONFIG_CAVIUM_OCTEON_SOC` is enabled.

## Control flow
Probe reads required DT properties `refclk-frequency`, `refclk-type-ss`, and `refclk-type-hs`, derives reference clock selector/FSEL/MPLL multiplier values, parses optional legacy `power` GPIO polarity data, allocates private state, maps UCTL registers, runs setup, programs endian mode, releases PHY reset, stores driver data, and populates child devices. Remove only depopulates children; there is no explicit power-down sequence.

## Dependencies
Depends on OF properties, platform MMIO resources, 64-bit MMIO/CSR access, bitfield helpers, delays, and optional Octeon SoC GPIO/clock CSR headers.

## Integration points
The compatible string is `cavium,octeon-7130-usb-uctl`. The driver prepares the Octeon UCTL wrapper so the `snps,dwc3` child can operate in host mode, including port-power-control wiring through Octeon GPIO output selection.

## Risks
The fallback non-Octeon read/write helpers are stubs, useful only for build coverage, not functional hardware access. Required clock properties cause probe failure if missing. Invalid clock strings fall back with warnings, which can hide DT mistakes. Remove does not reverse clock/PHY/power programming, so shutdown behavior relies on platform reset or child cleanup.

## Test/build signals
Build should cover both Octeon and non-Octeon configurations. Runtime signals include valid clock-divider selection, no `clock init failure`, correct reference-clock warnings for bad DT values, child DWC3 creation, host enumeration, and correct behavior of port power GPIO polarity.
