# Research: sources/linux/drivers/gpu/drm/omapdrm/dss/hdmi_phy.c

## Purpose
This file implements HDMI PHY helper logic: register dumping, lane mapping/polarity parsing, hardware lane configuration, PHY clock/frequency setup, and PHY MMIO initialization for OMAP4 vs OMAP5-class hardware.

## Important APIs/Data Structures
Public APIs are `hdmi_phy_dump()`, `hdmi_phy_parse_lanes()`, `hdmi_phy_configure()`, and `hdmi_phy_init()`. The implementation uses `struct hdmi_phy_data`, per-SoC `struct hdmi_phy_features`, `lane_function[]`, `lane_polarity[]`, and feature constants for OMAP44xx and OMAP54xx (`bist_ctrl`, `ldo_voltage`, `max_phy`).

## Control Flow
Initialization selects OMAP4 or OMAP5 feature data based on the supplied version and maps the `phy` resource. Lane parsing walks four differential pairs, validates pair adjacency and polarity, and stores the logical function and polarity per hardware lane. PHY configuration performs a dummy read after reset, optionally divides HFBITCLK for OMAP5+ through BIST control, selects the TX frequency output code from high/low bit clock values and max PHY rate, enables TXVALID/TMDSCLKEN, applies OMAP4 LDO voltage if needed, and programs lane remap/polarity fields.

## Dependencies
The file depends on `hdmi.h` register definitions/helpers, `omapdss.h`, `dss.h`, Linux platform resource mapping, and `seq_file`. It is called by top-level HDMI drivers after wrapper/PLL setup has provided bit clocks.

## Integration Points
`hdmi_parse_lanes_of()` feeds lane descriptors into `hdmi_phy_parse_lanes()`. `hdmi5.c` calls `hdmi_phy_init()` during probe and `hdmi_phy_configure()` during full power-on after PLL configuration. Debugfs HDMI dumps include `hdmi_phy_dump()`.

## Risks
Lane parsing rejects non-adjacent or out-of-range pairs, so DT lane bindings must match the PHY assumptions. `hdmi_phy_configure_lanes()` maps only known permutations and falls back to index 0 with a warning if the calculated lane config is unknown. Frequency output selection is hardware-sensitive, and the HFBITCLK/LFBITCLK split has different meaning on OMAP5+.

## Test/Build Signals
Build coverage comes from HDMI driver compilation. Runtime signals include successful PHY MMIO mapping, no lane parse errors, stable TMDS output, correct hotplug/power behavior, and debugfs dumps showing PHY control registers.
