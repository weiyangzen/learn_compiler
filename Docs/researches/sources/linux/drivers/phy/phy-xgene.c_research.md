# Research: sources/linux/drivers/phy/phy-xgene.c

## Purpose
This file implements the AppliedMicro X-Gene multi-purpose PHY driver, currently focused on SATA mode with an external differential clock. It programs CMU and SerDes registers through an indirect SDS interface, configures SATA lane parameters, performs PLL and receiver calibration, and exposes the PHY through a custom phandle xlate callback.

## Important APIs/Data Structures
- `struct xgene_phy_ctx` stores device state, generic PHY, selected mode, input clock type, SDS base, optional clock, and SATA override parameters.
- `struct xgene_sata_override_param` holds per-lane/per-speed transmit boost, eye, amplitude, pre-cursor, post-cursor, and speed settings.
- `sds_wr()`/`sds_rd()`, `cmu_*()`, and `serdes_*()` implement indirect register access helpers.
- `xgene_phy_ops` exposes `.init`.
- `xgene_phy_xlate()` stores the requested mode from the phandle argument and returns the single PHY.

## Control Flow
Probe maps the SDS resource, obtains an optional clock with `clk_get()`, loads SATA override properties or defaults, creates the generic PHY, and registers a provider with custom xlate. Init calls the SATA hardware initialization path with external differential clock and SSC disabled. The hardware path resets SDS blocks, selects SATA pin mode and speed, configures the PHY CMU, optionally enables SSC, programs both lanes, sets 20-bit PCS word mode, then retries PLL calibration up to ten times. After PHY configuration it toggles the optional clock as required by hardware and computes receiver calibration averages for each lane.

## Dependencies
The driver depends on generic PHY, platform MMIO resources, OF properties, clk APIs, delay helpers, and extensive hardware-specific register definitions in this file.

## Integration Points
Device tree consumers pass a mode argument through the PHY phandle; only `MODE_SATA` is supported by the initialization path. Board-level tuning can be supplied through `apm,tx-*` properties. The optional clock is toggled after PHY programming for hardware handoff.

## Risks
The code continues even after repeated PLL calibration failure, logging an error but returning success from the SATA init helper. Many register writes are magic hardware sequences, making regressions hard to spot without hardware. The global `preA3Chip` module parameter changes calibration and tuning behavior across all instances.

## Test/Build Signals
Build signals include the `apm,xgene-phy` platform driver and generic PHY provider. Runtime signals include successful indirect register command completion, no VCO calibration failure, expected receiver calibration logs, and SATA link bring-up on consumers using mode `MODE_SATA`.
