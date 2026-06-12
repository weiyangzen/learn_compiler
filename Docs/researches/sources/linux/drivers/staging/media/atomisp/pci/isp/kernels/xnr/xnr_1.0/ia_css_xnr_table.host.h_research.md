# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/xnr/xnr_1.0/ia_css_xnr_table.host.h

## Purpose
Declares the default XNR1 table object and its initialization function.

## Important APIs/Data Structures
Exports `default_xnr_table` and `ia_css_config_xnr_table()`.

## Control Flow
No executable flow. Consumers call the initializer before using the global table.

## Dependencies
Requires `struct ia_css_xnr_table` to be visible through including context.

## Integration Points
Included by `ia_css_xnr.host.h` and code that needs default table setup.

## Risks
This header does not include `ia_css_xnr_types.h` itself, so inclusion order matters.

## Test/Build Signals
Compile tests should include this header via normal XNR host paths and standalone if include hygiene is important.
