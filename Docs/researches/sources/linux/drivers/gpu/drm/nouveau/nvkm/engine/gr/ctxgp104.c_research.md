# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgp104.c

## Purpose
`ctxgp104.c` is a compact Pascal GP104 context function table. It does not define new algorithms or register tables; it selects a combination of GM107, GP100, GP102, GM200, GK104, and GF117 helpers with GP104 sizing values.

## Important APIs/Data Structures
- `gp104_grctx` is the exported `gf100_grctx_func`.
- It uses `gf100_grctx_generate_main` and `gk104_grctx_generate_unkn`.
- It reuses `gm107_grctx_generate_bundle`, `gp100_grctx_generate_pagepool`, `gp100_grctx_generate_attrib_cb`, and `gp102_grctx_generate_attrib`.
- It sets `bundle_size = 0x3000`, `bundle_token_limit = 0x900`, `pagepool_size = 0x20000`, `attrib_nr_max = 0x4b0`, `attrib_nr = 0x320`, `alpha_nr_max = 0xc00`, `alpha_nr = 0x800`, and `gfxp_nr = 0xba8`.

## Control Flow
Runtime follows the shared GF100 main generator. All substantive work is delegated through function pointers to reused helpers: bundle/pagepool setup, attribute CB sizing and patching, attribute layout, topology programming, TPC masks, SMID config, and register hooks.

## Dependencies
- Includes `ctxgf100.h`.
- Depends on helper implementations from GM107, GP100, GP102, GM200, GK104, and GF117 context code.
- Uses the `gf100_grctx_func` contract as the only local API surface.

## Integration Points
- `gp104_grctx` is selected by GP104 GR code.
- It intentionally omits GP102's `.r408840` hook while otherwise sharing the GP102 attribute layout and sizing profile.
- The function table ties GP104 to the Pascal `gfxp_nr` attribute-buffer model.

## Risks
- Because this file is only a composition table, regressions often come from mismatched helper assumptions rather than local logic.
- Omitting or adding one callback changes hardware programming without obvious code flow in this file.
- Sizing constants must remain compatible with `gp102_grctx_generate_attrib_cb_size()` and `gp102_grctx_generate_attrib()`.

## Test/Build Signals
- Build should catch missing external helper declarations.
- Runtime validation should focus on GP104 channel setup, context switching, bundle/pagepool allocation, and attribute-buffer sizing.
- If failures occur, compare GP104 callback selection against GP102 and GP107 because they share many helpers but differ in some constants and hooks.
