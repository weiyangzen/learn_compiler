# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/headca7d.c

## Purpose
`headca7d.c` implements the Blackwell/GB202-style head callback table using NVCA7D methods. It replaces context-DMA style cursor and output LUT programming with physical surface address programming while preserving the newer head abstraction.

## Important APIs/data structures
The file publishes `const struct nv50_head_func headca7d`. Private callbacks cover display ID, OR, procamp, dither, cursor set/clear, output LUT set/clear, mode, and viewport. It reuses `headc57d_olut()`, `head917d_curs_layout()`, `headc37d_curs_format()`, and `headc37d_static_wndw_map()`.

## Control flow
Cursor and OLUT setters split 64-bit offsets into high and low address methods, set physical NVM targets, enable the surface, and then program control/composition. OR depth is translated to explicit NVCA7D pixel-depth constants. Mode programming writes raster fields, progressive structure, pixel clock, and max pixel clock.

## Dependencies
It depends on `head.h`, `atom.h`, `core.h`, `pushc97b`, and `clca7d` register definitions. It assumes offsets in `nv50_head_atom` are physical addresses suitable for high/low programming.

## Integration points
`disp.c` selects newer modifier tables and Blackwell no-CTXDMA behavior while this file provides the matching head programming model. `display_id()` is used by SST/MST enable paths.

## Risks
Address programming uses `upper_32_bits()` and `lower_32_bits()` with low bits shifted by four; wrong alignment or address source breaks cursor/LUT fetches. Interlace is forced progressive in `headca7d_mode()`, which may limit unsupported modes. Invalid depth mapping returns `-EINVAL` after warning.

## Test/build signals
Build validates NVCA7D and pushc97b definitions. Runtime signals include cursor and output LUT scanout on GB202-class hardware, display ID updates, progressive modesets, and absence of CTXDMA-related failures.
