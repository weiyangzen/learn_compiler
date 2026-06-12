# Research: sources/linux/drivers/staging/media/atomisp/pci/sh_css_version.c

## Purpose
This file builds the public CSS version string reported by AtomISP, combining the CSS software version for the active ISP generation with the firmware version.

## Important APIs/Data Structures
`ia_css_get_version(char *version, int max_size)` selects `ISP2400_CSS_VERSION_STRING` or `ISP2401_CSS_VERSION_STRING` based on `IS_ISP2401`, appends `FW:`, appends `sh_css_get_fw_version()`, and terminates the report with `; `.

## Control Flow
The function chooses the CSS version string, checks that the destination buffer can hold CSS text plus firmware text and fixed separators, then uses `strscpy()` and `strcat()` to assemble the result. It returns `-EINVAL` when the buffer is too small.

## Dependencies
It depends on AtomISP platform macros, CSS version data, CSS error values, and firmware version retrieval from `sh_css_firmware.h`.

## Integration Points
Version queries from driver or userspace-facing diagnostics call this function to expose CSS/FW build identity.

## Risks
The function trusts `sh_css_get_fw_version()` to return a valid string and uses repeated `strcat()` after a manual size check. The check must remain aligned with separator lengths if formatting changes.

## Test and Build Signals
Build signals include version macros and firmware helpers resolving. Runtime signals include correct ISP2400 versus ISP2401 version selection, `-EINVAL` for undersized buffers, and complete strings for diagnostics.
