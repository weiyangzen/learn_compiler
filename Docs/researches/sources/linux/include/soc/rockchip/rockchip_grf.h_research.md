# Research: sources/linux/include/soc/rockchip/rockchip_grf.h

## Purpose
This header provides common Rockchip DDR type identifiers shared by SoC-specific GRF headers and memory-related consumers.

## Important APIs/Data Structures
The anonymous enum defines `ROCKCHIP_DDRTYPE_DDR3`, `ROCKCHIP_DDRTYPE_LPDDR2`, `ROCKCHIP_DDRTYPE_LPDDR3`, `ROCKCHIP_DDRTYPE_LPDDR4`, `ROCKCHIP_DDRTYPE_LPDDR4X`, and `ROCKCHIP_DDRTYPE_LPDDR5` with their numeric encodings.

## Control Flow
No control flow exists in this header. Consumers compare decoded GRF DRAM type fields against these enum constants.

## Dependencies
The file is self-contained and has no includes.

## Integration Points
It integrates with SoC-specific files such as RK3399/RK3568/RK3588 GRF definitions and with DRAM/devfreq/memory-controller code that needs common names for DDR type encodings.

## Risks
The numeric values must match firmware/hardware encodings. Adding new memory types requires preserving existing values because callers compare raw register fields against them.

## Test/Build Signals
Build signals are memory-related Rockchip code compiling with this enum. Runtime signals include correct branch selection for DDR3, LPDDR variants, and LPDDR5-specific behavior.
