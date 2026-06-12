# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/wb/wb_1.0/ia_css_wb.host.h

## Purpose
Declares the host interface for WB1 white balance encoding and debug output.

## Important APIs/Data Structures
Exports `default_wb_config`, `ia_css_wb_encode()`, `ia_css_wb_dump()`, and `ia_css_wb_debug_dtrace()`. It binds public `ia_css_wb_config` to ISP `sh_css_isp_wb_params`.

## Control Flow
No executable flow. Callers use it to encode host gains into ISP parameter memory and optionally trace values.

## Dependencies
Includes `ia_css_wb_types.h` and `ia_css_wb_param.h`.

## Integration Points
Included by ISP parameter configuration code for white balance.

## Risks
The dump functions may be conditionally absent depending on debug macros in the implementation; callers must follow build configuration expectations.

## Test/Build Signals
Compilation catches signature or type drift. WB parameter tests should validate default and non-default gain encoding.
