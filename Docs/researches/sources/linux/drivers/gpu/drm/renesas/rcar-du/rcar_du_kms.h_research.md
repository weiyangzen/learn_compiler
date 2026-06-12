# Research: sources/linux/drivers/gpu/drm/renesas/rcar-du/rcar_du_kms.h

## Purpose
`rcar_du_kms.h` declares the R-Car DU KMS-facing format metadata and helper APIs for modeset initialization, dumb-buffer creation, and PRIME import.

## Important APIs/Data Structures
- `struct rcar_du_format_info` stores DRM fourcc, V4L2 pixel format, bits-per-pixel, number of planes, horizontal subsampling, and Gen2 register encodings (`pnmr`, `edf`).
- Public functions: `rcar_du_format_info()`, `rcar_du_modeset_init()`, `rcar_du_dumb_create()`, and `rcar_du_gem_prime_import_sg_table()`.

## Control Flow
- No executable flow beyond declarations.
- `rcar_du_kms.c` uses these APIs as the mode-setting front door, while `rcar_du_plane.c` uses format info for atomic checks and register programming.

## Dependencies
- Includes Linux types and forward-declares DRM, GEM, DMA-buf, SG table, and DU device structures.
- Depends on V4L2 pixel format identifiers through the implementation file.

## Integration Points
- Included by CRTC, KMS, plane, and driver code.
- Format metadata is the shared contract between framebuffer validation and plane register setup.

## Risks
- `bpp`, `planes`, and `hsub` values must remain consistent with framebuffer validation and plane scanout programming.
- Gen2-only `pnmr` and `edf` fields are unused for some Gen3-only formats, so callers must gate by generation.

## Test/Build Signals
- Compile validation from all core DU objects.
- Runtime validation comes from successful creation and scanout of every advertised format.
