# Research: sources/linux/drivers/gpu/drm/radeon/r300_reg.h

## Purpose

This header is a broad R300 register map for the 3D pipeline. It names surface tiling modes, vertex/viewport/VAP registers, geometry and raster controls, texture units, pixel shader program and parameter registers, render-backend color/depth/AA registers, HyperZ/CMASK-related registers, and vertex program instruction encodings.

## Important APIs/Data Structures

- The file exports macros only; it defines no functions or C data structures.
- Surface and tiling definitions include `R300_SURF_TILE_*`, `R300_GB_TILE_CONFIG`, pipe-count selectors, tile-size controls, and texture/color/depth tiling bits.
- VAP/vertex definitions cover viewport scale/offset registers, vertex formats, input routing, point/line/triangle controls, program upload address/data, clipping, PVS control, and immediate vertex data registers.
- Raster and scan conversion definitions include GA/GB/RE/RS/SC registers such as multisample positions, culling, polygon mode, shade/fog, scissor/clip rectangles, edge rules, HyperZ enable, and route/interpolator setup.
- Texture definitions cover `R300_TX_ENABLE`, per-unit filter/size/format/pitch/offset/chroma/border registers, texture coordinate type, format IDs, DXT/ATI compressed formats, pitch/rounding fields, and tiling flags.
- Pixel shader definitions cover PFS control, node, texture instruction, ALU instruction, and constant parameter register ranges.
- Render-backend definitions cover blend control, color mask, color offsets/pitches, AA resolve state, depth/stencil format/control, z-cache, bandwidth controls, Z/HIZ/ZMASK offsets and pitches, and z-pass query state.
- Vertex-program instruction macros encode output opcodes, register classes/indexes, write masks, input classes, selectors, and primitive type fields.

## Control Flow

- There is no executable control flow.
- Runtime users combine these constants with MMIO writes, ring `PACKET0()` emissions, and command-stream validation switch statements.
- Register ranges in this header are often used as arithmetic bases, for example texture unit or color-buffer register arrays spaced by four bytes.

## Dependencies

- The header has no include dependencies beyond the including C file's integer types and bit operations.
- It assumes R300/R400-family register layout and naming; some macros are guesses or document generation-specific behavior in comments.
- Consumers must provide register access helpers, packet builders, ASIC family checks, and privilege/relocation validation.

## Integration Points

- `r300.c` uses many of these definitions for ring startup, fence emission, pipe/tile setup, CS validation, texture state tracking, and color/depth buffer tracking.
- 3D command generation paths use the register constants to program viewport, vertex, texture, pixel shader, blend, color, depth, and AA state.
- HyperZ, CMASK, and z-pass query paths depend on the depth and render-backend definitions to enforce privileged access and validate clear/query packets.
- Pipe and tile configuration definitions integrate with GPU initialization in R300 and R420-family setup code.

## Risks

- The file is a hardware contract with no type safety. Mistyped offsets or wrong bit masks can break rendering, validation, or GPU stability.
- Some register names are marked as guesses, so users should treat them as empirically derived rather than strongly documented hardware interfaces.
- Many register blocks are arrays by convention; bad index math can target adjacent units or unrelated state.
- Texture format, compression, pitch, and tiling definitions must stay aligned with command-stream tracking or validation can undercount memory access.
- R300/R420/R500 differences are intermixed. Callers must gate format and register use by family where required.

## Test/Build Signals

- Build signal: C files including this header should compile without missing register or bit definitions used by R300/R420 paths.
- Runtime signal: correct 3D rendering, texture sampling, pixel shader execution, depth/stencil behavior, AA resolve, and pipe/tile setup on R300-class hardware.
- Validation signal: command-stream parsers should accept known-good register programming and reject unsupported formats/registers based on these constants.
- Regression signal: render corruption, invalid tiling, broken depth/HyperZ behavior, or accepted unsafe CS state can indicate stale or incorrect definitions.
