# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/hdmi_phy.c

## Purpose
This file programs and describes the HDMI transmit PHY shared by OMAP4 and OMAP5/DRA7 HDMI paths. It maps the PHY register block, selects feature variants, parses lane mapping from DT/default data, configures lane order/polarity, sets clock output mode, and dumps PHY registers.

## Important APIs/data structures
Public APIs are `hdmi_phy_dump()`, `hdmi_phy_parse_lanes()`, `hdmi_phy_configure()`, and `hdmi_phy_init()`. `struct hdmi_phy_features` captures variant booleans for BIST control, LDO voltage programming, and maximum PHY threshold. `struct hdmi_phy_data` carries base address and per-lane function/polarity arrays.

## Control flow
`hdmi_phy_init()` chooses feature data based on `omapdss_get_version()` and maps the `"phy"` resource. `hdmi_phy_parse_lanes()` accepts four differential lane pairs encoded as eight indices, validates each pair and polarity, and fills lane function/polarity arrays. `hdmi_phy_configure()` does a dummy read to ensure reset completion, optionally divides HFBITCLK by two through BIST control, chooses `freqout` from high/low bit clock relationship and max PHY threshold, enables TXVALID/TMDSCLKEN, optionally sets max LDO voltage, and calls `hdmi_phy_configure_lanes()` to write pad mux and polarity fields.

## Dependencies
It depends on `dss.h`, `hdmi.h`, Linux platform I/O, and `omapdss_get_version()`. It is initialized by HDMI platform drivers and receives clocks computed by `hdmi_pll_compute()`.

## Integration points
`hdmi5.c` calls `hdmi_phy_init()` during bind and `hdmi_phy_configure()` during full power-on before setting PHY power through the wrapper. `hdmi_common.c` delegates DT lane parsing to `hdmi_phy_parse_lanes()`. Debugfs HDMI dumps include `hdmi_phy_dump()`.

## Risks
The file stores `phy_feat` as a global pointer, so concurrent different PHY variants would not be independent. Lane parsing is strict and maps only adjacent differential pairs. `hdmi_phy_configure_lanes()` searches a fixed 24-entry pad configuration table and falls back to entry 0 on unexpected function permutations after warning. Clock threshold decisions are hardware-specific and can affect signal integrity.

## Test/build signals
Build requires the HDMI PHY register macros from `hdmi.h`. Runtime signals include successful `"phy"` ioremap, accepted DT lane map, working hotplug/video after PHY power-on, and readable PHY debugfs registers. Unsupported DSS versions return `-ENODEV` from `hdmi_phy_init()`.
