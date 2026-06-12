# Research: sources/linux/drivers/staging/media/atomisp/pci/atomisp_tables.h

## Purpose
Provides static CSS image-effect tables used by AtomISP controls and parameter programming.

## Important APIs/Data Structures
Defines `ia_css_cc_config` matrices for sepia, negative, and mono effects, several `ia_css_macc_table` color tables for skin/blue/green adjustments, and a `ia_css_ctc_table` vivid contrast/color table.

## Control Flow
There is no runtime control flow. Consumers include the header and select/copy the static tables when applying image effects.

## Dependencies
Depends on `sh_css_params.h` for CSS color-correction, MACC, and CTC table types and expected table dimensions.

## Integration Points
Integrates with AtomISP ISP parameter update paths that fill `atomisp_css_params` and eventually CSS `ia_css_isp_config` fields.

## Risks
The variables are `static` in a header, so every translation unit that includes it gets private copies. Table constants are hardware/firmware-tuned; accidental edits can create visible color regressions while still compiling.

## Test/Build Signals
Compilation validates type shape. Useful runtime signals are V4L2 color-effect controls producing expected visual output and no CSS parameter upload errors.
