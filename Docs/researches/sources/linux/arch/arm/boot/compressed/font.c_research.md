# Research: sources/linux/arch/arm/boot/compressed/font.c

## Purpose
This file imports the Acorn 8x8 font data into the decompressor build for configurations that need simple text rendering during early boot debugging.

## Important APIs/data structures
- It includes `../../../../lib/fonts/font_acorn_8x8.c`.

## Control flow
- No executable logic exists locally; the file contributes font data symbols.

## Dependencies
- Depends on the generic font source under `lib/fonts/`.
- Built conditionally from the compressed Makefile for Acorn-specific debug output paths.

## Integration points
- Supports decompressor debug/text output routines that require a bitmap font, such as legacy framebuffer-style diagnostics.

## Risks
- Very low local risk; incorrect font inclusion would only affect early visual debug output.

## Test/build signals
- Successful builds on configs that add `font.o` are the main signal.
