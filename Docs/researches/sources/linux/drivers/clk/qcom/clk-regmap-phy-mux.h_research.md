# Research: sources/linux/drivers/clk/qcom/clk-regmap-phy-mux.h

## Purpose
- Declares the descriptor and semantic contract for PHY/source-parking mux clocks.

## Important APIs/Data Structures
- `struct clk_regmap_phy_mux` contains the mux register offset and embedded `clk_regmap`.
- The file-level comment explains the intended semantics: PHY source means enabled, reference source means disabled from the framework’s perspective.
- Declares `clk_regmap_phy_mux_ops`.

## Control Flow
- Drivers instantiate the struct and assign the declared ops so the implementation can interpret enable/disable as source selection.

## Dependencies
- Depends on `clk-regmap.h`.
- Implementation lives in `clk-regmap-phy-mux.c`.

## Integration Points
- Designed for UFS and similar PHY clocks where parking on a safe reference source is part of power sequencing.

## Risks
- The abstraction can be counterintuitive because disable does not mean no toggling; it means safe-source selection.

## Test/Build Signals
- Build-time consistency with the implementation is the primary signal.
- Runtime validation comes from correct interaction with PHY/GDSC power flows.
