# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn31/dcn31_dio_link_encoder.h

## Purpose
Declares DCN3.1 link encoder register lists, DPCS field maps, constructors, DIO PHY mux control, DP output controls, USB-C alt-mode helpers, and hardware initialization.

## Important APIs/Data Structures
- `LE_DCN31_REG_LIST(id)` extends DCN3 with `DP_DPHY_INTERNAL_CTRL` and global `DIO_LINKA-F_CNTL` registers.
- `LINK_ENCODER_MASK_SH_LIST_DCN31(mask_sh)` lists FEC, TMDS, AUX, and DIO link mux fields.
- `DPCS_DCN31_REG_LIST(id)` and `DPCS_DCN31_MASK_SH_LIST(mask_sh)` expose RDPCS/RDPCSPIPE PHY, FIFO, MPLL, fuse, interrupt, scratch, and DP-alt fields.
- `DPCS_DCN314_REG_LIST(id)` provides a reduced related register set for DCN314.
- Prototypes cover full and minimal construction, HPO/DIO muxing, DP/MST enable, output disable, alt-mode query, max-link-cap adjustment, and `enc31_hw_init()`.

## Control Flow
The header is declarative. Including resource files expand the macros to build register tables, while runtime code calls the declared constructors and function implementations.

## Dependencies
It includes `dcn30/dcn30_dio_link_encoder.h` and inherits DCN3 link encoder base declarations and data structures.

## Integration Points
This header is a common base for later DCN link encoders that reuse DIO PHY mux and DP-alt logic. It also provides the DPCS register surface for PHY programming and capability detection.

## Risks
The DPCS mask list is large and hardware-sensitive. Incorrect field definitions can affect PHY reset, lane enable, MPLL configuration, DP-alt interrupts, FEC, and FIFO behavior. The DIO mux macros expose only `DIO_LINKA` fields for masks, so resource code must map equivalent per-link fields correctly.

## Test/Build Signals
Compile-time signals include missing register fields in generated tables. Runtime signals include DIO mux selection, USB-C DP-alt reporting, lane count clamping, PHY/FIFO programming, FEC status, and DP/MST output on DCN3.1-family hardware.
