# Research: sources/linux/drivers/gpu/drm/radeon/si_reg.h

## Purpose

`si_reg.h` is a small Southern Islands register-definition header focused on display hot-plug GPIO and graphics surface control fields. It provides register offsets and bitfield encoding macros used by Radeon display/graphics setup code to program SI display controller and framebuffer surface format/tile attributes.

The file is not a complete SI register database. It contains only a narrow set of SI-specific definitions that supplement the broader Radeon register headers.

## Important APIs/data structures

This header defines preprocessor constants only. There are no functions or C data structures.

Important register offsets include:

- `SI_DC_GPIO_HPD_MASK`, `SI_DC_GPIO_HPD_A`, `SI_DC_GPIO_HPD_EN`, and `SI_DC_GPIO_HPD_Y` for hot-plug-detect GPIO control.
- `SI_GRPH_CONTROL` for graphics plane/surface control.

Important field macros for `SI_GRPH_CONTROL` include:

- `SI_GRPH_DEPTH(x)` plus depth values for 8, 16, and 32 bits per pixel.
- `SI_GRPH_NUM_BANKS(x)`, bank count values, bank width/height fields, tile split fields, macro-tile aspect fields, array mode fields, and pipe configuration fields.
- `SI_GRPH_FORMAT(x)` plus format enumerants for 8-bpp indexed, 16-bpp ARGB/RGB/mono variants, and 32-bpp ARGB/BGRA/RGB packed variants.
- Address/surface layout constants such as `SI_ADDR_SURF_2_BANK`, `SI_ADDR_SURF_8_BANK`, `SI_ADDR_SURF_TILE_SPLIT_1KB`, `SI_GRPH_ARRAY_2D_TILED_THIN1`, and pipe configurations like `SI_ADDR_SURF_P8_32x64_32x32`.

## Control flow

As a macro-only header, it has no runtime control flow. Its control-flow role is at compile time: including C files combine these macros with runtime mode, framebuffer, and tiling information to construct register values for display scanout or surface programming.

The macros generally follow a simple pattern: mask caller input to a small field width and shift into the SI register field location. Enumerated constants provide the raw values expected by those fields.

## Dependencies

The header has no includes and only relies on standard C preprocessor behavior. It is guarded by `__SI_REG_H__`.

Consumers must know the corresponding SI register programming model and usually include broader Radeon headers for register I/O macros. The numeric offsets and field locations are hardware ABI constants and depend on Southern Islands display/graphics register layout.

## Integration points

The primary integration point is Radeon display and framebuffer code that configures SI graphics planes, tiling, surface layout, and HPD GPIOs. The macros can be ORed together to produce the value written to `SI_GRPH_CONTROL`, while the HPD offsets can be used with common `RREG32`/`WREG32` register accessors.

This header complements larger register headers such as `sid.h`, `evergreen_reg.h`, and Radeon display code. It is intentionally narrow, so users often need additional definitions from other Radeon headers for complete mode-setting flows.

## Risks

Because these are raw hardware constants, any incorrect shift, field width, or enumerant can cause display corruption, invalid scanout layout, or HPD misbehavior. The macros mask input values but do not validate semantic compatibility, such as whether a format is valid for a given depth or whether a tiling configuration matches memory layout.

The file defines multiple field-value constants with overlapping numeric values in different contexts. Callers must use them only with the matching field macro; for example, format values depend on selected depth, and bank/tile/pipe constants are not interchangeable.

## Test/build signals

Compile-time validation is limited to successful inclusion and macro expansion. Runtime validation comes from display bring-up: correct HPD detection, successful framebuffer scanout, no corruption when selecting tiled or linear modes, and consistency between programmed `SI_GRPH_CONTROL` values and the memory layout produced by Radeon address/tiling code.

Useful review signals are call sites that combine `SI_GRPH_*` and `SI_ADDR_SURF_*` values. They should construct fields with the appropriate macros and should not shift or mask these constants a second time.
