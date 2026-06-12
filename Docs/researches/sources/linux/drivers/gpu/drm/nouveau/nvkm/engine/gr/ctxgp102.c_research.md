# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgp102.c

## Purpose
`ctxgp102.c` defines the Pascal GP102 context variant. It reuses GP100 pagepool and CB programming, but introduces a `gfxp_nr`-based attribute layout and a special register hook for `0x408840`.

## Important APIs/Data Structures
- `gp102_grctx_generate_r408840()` clears bits 0 and 1 of register `0x408840`.
- `gp102_grctx_generate_attrib()` patches alpha, attribute, and graphics pipeline (`gfxp`) layout values per active PPC.
- `gp102_grctx_generate_attrib_cb_size()` computes context buffer size from alpha maximums and `gfxp_nr` per PPC/TPC capacity, aligned to 128 bytes.
- `gp102_grctx` is the exported `gf100_grctx_func`.
- The function table introduces `.gfxp_nr = 0xba8`.

## Control Flow
The common main path calls GP102 attribute callbacks. Attribute generation writes global limits, then iterates GPCs and PPCs. For each active PPC it calculates alpha size, attribute size, and graphics-pipeline size, patches PPC and GPC-unit offsets, advances the alpha and attribute/gfxp cursors, and writes final synchronization/control values to `0x4181e4` and `0x41befc`.

## Dependencies
- Includes `ctxgf100.h` and `<subdev/fb.h>`.
- Reuses GM107 bundle generation, GP100 pagepool and attribute-CB programming, GM200 topology helpers, GP100 SMID config, and GF117 ROP mapping.
- Uses `PPC_UNIT`, `GPC_UNIT`, `gf100_grctx_patch_wr32`, and `nvkm_mask()`.

## Integration Points
- `gp102_grctx_generate_attrib` and `gp102_grctx_generate_attrib_cb_size` are reused by GP104/GP107 through their function tables.
- `gp102_grctx` adds `.r408840`, making GP102 slightly different from GP104/GP107 even when many sizing fields match GP104.
- The `.gfxp_nr` field is central to Pascal context buffer layout for this family.

## Risks
- Buffer sizing and per-PPC offset calculation depend on `gfxp_nr`; incorrect values can underallocate or mispatch context memory.
- GP102 writes an additional GPC unit register `0x0c44 + ppc * 4`; derivative files that reuse the helper inherit this behavior.
- The `r408840` bit clear is GP102-specific and should not be assumed for all Pascal chips.

## Test/Build Signals
- Build should confirm the GP102 helpers are link-visible to GP104/GP107.
- Runtime validation should include workloads that use graphics-pipeline state heavily and exercise multiple PPCs.
- Watch for context allocation-size mismatches, `0x408840` register regressions, and PGRAPH faults after attribute patching.
