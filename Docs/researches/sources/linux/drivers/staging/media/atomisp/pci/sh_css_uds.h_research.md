# Research: sources/linux/drivers/staging/media/atomisp/pci/sh_css_uds.h

## Purpose
This header defines compact UDS and crop-position structures shared by AtomISP CSS pipeline metadata.

## Important APIs/Data Structures
`struct sh_css_uds_info` stores current horizontal/vertical scaling increments and crop center coordinates as four 16-bit values. `struct sh_css_crop_pos` stores x/y crop position as two 16-bit values. Size macros describe their firmware bit widths.

## Control Flow
There is no executable flow. Pipeline and firmware ABI structures embed these compact records when passing UDS and crop state.

## Dependencies
The header depends only on CSS type support for `u16`.

## Integration Points
Comments identify use from `pipeline_global.h` and `sh_css_internal.h`. The structures also align conceptually with UDS parameters in `sh_css_params.h`.

## Risks
The structures are firmware-facing and intentionally narrow. Overflow or unit mismatch in scaling/crop values would be truncated to 16 bits. Size macros must remain consistent with the firmware ABI.

## Test and Build Signals
Build signals are successful inclusion in pipeline structures. Runtime signals include correct digital zoom/crop behavior and matching host/SP interpretation of UDS metadata.
