# Research: sources/linux/drivers/media/platform/ti/omap3isp/ispcsiphy.c

## Purpose

`ispcsiphy.c` manages the shared OMAP3 CSI PHY frontends used by CSI-2 and, on some revisions, CCP2. It selects board routing through system-control registers, validates and programs clock/data lane mappings, computes D-PHY timing values from pipeline rates, powers the PHY up/down, and serializes ownership so only one media entity can use a PHY at a time.

## Important APIs/Data Structures

- Public functions are `omap3isp_csiphy_acquire()`, `omap3isp_csiphy_release()`, `omap3isp_csiphy_init()`, and `omap3isp_csiphy_cleanup()`.
- Private routing helpers are `csiphy_routing_cfg_3630()`, `csiphy_routing_cfg_3430()`, and `csiphy_routing_cfg()`.
- Power helpers are `csiphy_power_autoswitch_enable()` and `csiphy_set_power()`.
- `omap3isp_csiphy_config()` validates `struct isp_csiphy_lanes_cfg`, programs `ISPCSIPHY_REG0/1`, and updates `ISPCSI2_PHY_CFG`.
- `struct isp_csiphy` from `ispcsiphy.h` contains the ISP pointer, mutex, owning CSI-2 device, regulator, acquiring media entity, register resources, and data-lane capacity.

## Control Flow

Acquisition checks for a regulator, locks the PHY mutex, enables power, resets the owning CSI-2 controller, marks the acquiring media entity, configures lane routing/timing, powers the PHY on for revision 15.0, and enables PHY auto power switching. On failure it clears ownership and returns the error. Release locks the same mutex, recovers the external bus config from the owning pipeline, disables routing and auto power, powers off revision-15.0 PHYs, disables the regulator, and clears the owner.

Initialization seeds PHY2 for CSI2a with its CSI2A config and CSIPHY2 register resources on all revisions, initializes PHY1 minimally, and completes PHY1 setup for CSI2c only on revision 15.0. Cleanup destroys both mutexes.

## Dependencies

This file depends on `isp.h` for pipeline/bus configuration and device state, `ispreg.h` for system-control and PHY register fields, `ispcsiphy.h` for the state struct, Linux `regmap` for SCM/syscon access, Linux regulator APIs, and `omap3isp_csi2_reset()` from `ispcsi2.c`.

## Integration Points

CSI-2 stream start and CCP2 stream start call `omap3isp_csiphy_acquire()` before programming their receiver blocks. Stream stop calls `omap3isp_csiphy_release()`. The PHY code consumes the same external bus configuration as the receiver modules, so lane positions, polarities, interface type, number of lanes, external pixel rate, and external width must be coherent across sensor platform data and pipeline negotiation.

## Risks

PHY routing is highly revision-specific. OMAP3430 only has configurable CCP2B on PHY1, while OMAP3630 has separate camera PHY control fields and CSI1 RX selection. Lane validation rejects duplicated data positions, invalid polarity/position values, too many lanes, clock lane position 0, and clock/data overlap; bad board data will fail stream start. `omap3isp_csiphy_acquire()` enables the regulator before reset/config and relies on `done` cleanup paths; failures before revision-15.0 power-on leave regulator disable handling to the current branch behavior, so error-path review is important. Timing math depends on `pipe->external_rate`, `external_width`, and active lane count.

## Test/Build Signals

Build signals include valid `regmap`, regulator, and `ispreg.h` macro use. Runtime signals include successful regulator acquisition, successful CSI-2 reset, no "CSI2 CIO set power failed" messages, valid lane programming for each sensor interface, clean mutual exclusion when two entities contend for one PHY, and correct route restoration after off-mode or stream restart.
