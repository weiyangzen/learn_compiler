# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dce112/dce112_clk_mgr.h

## Purpose
`dce112_clk_mgr.h` declares the DCE112 clock-manager constructor and reusable DCE112 clock programming helpers.

## Important APIs/Data Structures
It declares `dce112_clk_mgr_construct`, `dce112_set_clock`, `dce112_set_dispclk`, and `dce112_set_dprefclk`.

## Control Flow
The header has no executable flow. It exposes the DCE112 programming sequence to its implementation and to later managers that reuse DCE112 clock setting.

## Dependencies
It relies on declarations of `dc_context`, `clk_mgr_internal`, and `clk_mgr` from surrounding clock-manager headers.

## Integration Points
`clk_mgr.c` calls the constructor for supported VI ASICs. `dce120_clk_mgr.c` includes this header and calls `dce112_set_clock` during DCE12 clock updates.

## Risks
The set-clock helpers assume DCE112-compatible BIOS `set_dce_clock` semantics. Reusing them on later hardware requires matching command-table behavior and ASIC special cases.

## Test/Build Signals
Compilation of DCE112 and DCE120 managers validates the prototypes. Runtime coverage comes from display and DP reference clock updates on DCE112/DCE120 hardware.
