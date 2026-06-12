# Research: sources/linux/drivers/clk/qcom/clk-regmap-phy-mux.c

## Purpose
- Implements a special regmap-backed mux abstraction that treats selecting the PHY source as “clock enabled” and selecting the reference source as “clock disabled.”
- Supports PHY pipe or symbol clock handoff patterns where gating is modeled as parking the source on a safe reference clock.

## Important APIs/Data Structures
- `phy_mux_is_enabled()` reads a two-bit mux field and interprets `PHY_MUX_PHY_SRC` versus `PHY_MUX_REF_SRC` as the enabled state.
- `phy_mux_enable()` and `phy_mux_disable()` simply switch the mux field between PHY and reference source encodings.
- Exported ops table `clk_regmap_phy_mux_ops` exposes these semantics to the common clock framework.

## Control Flow
- Enable updates the field to the PHY source.
- Disable updates the field to the reference source.
- Is-enabled reads the mux and warns if the value is neither of the expected encodings, giving visibility into unsupported hardware states.

## Dependencies
- Uses `clk-regmap.h`, `clk-regmap-phy-mux.h`, regmap, and Linux bitfield helpers.

## Integration Points
- Intended for PHY drivers or clock controllers that need the clock framework to coordinate source parking around GDSC or PHY power sequencing.
- The abstraction lets generic enable/disable calls map onto safe-source switching without inventing a separate control API.

## Risks
- The enabled-state definition is semantic rather than electrical; consumers need to understand that “disabled” still means the mux outputs a reference clock.
- Unexpected field encodings trigger warnings but are not otherwise recovered.

## Test/Build Signals
- Exported ops table signals reuse in PHY-related clock definitions.
- Runtime validation is the expected source parking behavior during PHY power transitions.
