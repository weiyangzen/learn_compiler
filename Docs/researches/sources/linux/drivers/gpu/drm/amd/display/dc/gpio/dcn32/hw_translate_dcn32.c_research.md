# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_translate_dcn32.c

## Purpose
Implements GPIO translation for the DCN 3.2-family register layout.

## Important APIs/Data Structures
Exports `dal_hw_translate_dcn32_init(struct hw_translate *tr)`. The static function table exposes forward and reverse translation functions.

## Control Flow
Forward translation decodes generic, HPD, GSL, DDC1-5, and VGA DDC offsets. Reverse translation maps DDC data/clock lines, generic A-D, HPD1-5, and GSL values, then fills companion register offsets/masks.

## Dependencies
Uses DCN 3.2 offset/mask headers and DCN base macros.

## Integration Points
Used by GPIO service creation and pin-info flows for DCN 3.2+ versions that dispatch to this translator.

## Risks
HPD6 and DDC6 are not mapped in this translator, matching later reduced hardware exposure. Code ported from DCN3.0 must not assume those lines exist.

## Test/Build Signals
Build validates generated field names. Runtime checks should cover HPD1-5, DDC1-5, and VGA DDC translation.
