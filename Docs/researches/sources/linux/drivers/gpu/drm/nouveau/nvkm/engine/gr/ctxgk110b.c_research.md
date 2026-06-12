# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgk110b.c

## Purpose
`ctxgk110b.c` defines the GK110B-specific override for Kepler PGRAPH context generation. It is a small derivative of GK110 that replaces the TPC SM initialization table and adjusts context sizing/token parameters while reusing most GK110 packs and common callbacks.

## Important APIs/Data Structures
- `gk110b_grctx_init_sm_0[]` is a `gf100_gr_init` table for SM registers in the `0x419e00` to `0x419f7c` range.
- `gk110b_grctx_pack_tpc[]` composes PE, GK110 TEX/MPC/L1C tables, and the GK110B SM table.
- `gk110b_grctx` is the exported `gf100_grctx_func` instance.
- The function table inherits GK110 hub/GPC/PPC/ICMD/MTHD packs and GK104/GF100/GF117 common generators.

## Control Flow
The common `gf100_grctx_generate_main` flow consumes `gk110b_grctx`. Compared with GK110, the table traversal differs only when it reaches `.tpc`, where `gk110b_grctx_pack_tpc` supplies GK110B SM defaults. Register hooks `.r419eb0` and `.r419f78` still point to the GK110 helper functions.

## Dependencies
- Includes `ctxgf100.h`.
- Reuses symbols from `ctxgk110.c`, GF117 PE initialization, and GK104/GF100 shared context helpers.
- Depends on the same register-patching and MMIO primitives used by the common generator through included declarations.

## Integration Points
- Exposes `gk110b_grctx` for the GPU-specific GR implementation to select.
- Integrates with GK110 common packs by direct function-table references.
- Adjusts `.bundle_token_limit` to `0x600`, which affects bundle context programming through the shared bundle generator.

## Risks
- Since most of the implementation is inherited from GK110, incompatibilities can hide in the small SM table delta.
- Bundle token limit changes are easy to overlook and can affect FIFO/bundle state behavior even though this file looks table-only.
- Editing reused references may accidentally make GK110B diverge from intended GK110 common behavior.

## Test/Build Signals
- Compile/link should confirm all inherited GK110 pack symbols are visible.
- Runtime signal is successful context generation and shader execution on GK110B hardware.
- Regressions would likely appear as TPC/SM context restore problems, bundle token exhaustion, or PGRAPH context-switch faults.
