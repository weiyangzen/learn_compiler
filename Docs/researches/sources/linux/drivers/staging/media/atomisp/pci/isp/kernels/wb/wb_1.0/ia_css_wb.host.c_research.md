# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/wb/wb_1.0/ia_css_wb.host.c

## Purpose
Implements host-side white balance default parameters, fixed-point encoding, and debug dumping.

## Important APIs/Data Structures
`default_wb_config` sets `integer_bits` to 1 and all gains to 32768. `ia_css_wb_encode()` converts `ia_css_wb_config` into `sh_css_isp_wb_params`. Optional debug functions dump encoded and public config values.

## Control Flow
Encoding computes `gain_shift = uISP_REG_BIT - integer_bits`, then applies `uDIGIT_FITTING()` to Gr, R, B, and Gb gains using `16 - integer_bits` source precision.

## Dependencies
Uses `ia_css_types.h`, `sh_css_defs.h`, `sh_css_frac.h`, optional `ia_css_debug.h`, and `ia_css_wb.host.h`.

## Integration Points
Called during ISP parameter encoding for the WB1 block.

## Risks
Invalid `integer_bits` can produce unexpected shifts and gain scaling. Debug code is compiled out under `IA_CSS_NO_DEBUG`.

## Test/Build Signals
Build should cover debug and no-debug configurations. Image tests should verify neutral gains and per-channel gain changes.
