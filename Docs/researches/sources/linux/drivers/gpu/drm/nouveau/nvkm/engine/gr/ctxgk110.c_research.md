# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgk110.c

## Purpose
`ctxgk110.c` defines the GK110 Nouveau PGRAPH context layout for Kepler-class GPUs. It is primarily a register-table file: it lists initial method, hub, GPC, TPC, PPC, and command/register defaults, then publishes `gk110_grctx` as the `gf100_grctx_func` implementation used by the common GF100-era context generator.

## Important APIs/Data Structures
- `struct gf100_gr_init` arrays encode register initialization tuples of address/index, count, stride, and value.
- `struct gf100_gr_pack` arrays group those init arrays by hardware block: hub, GPC, TPC, PPC, ICMD, and MTHD.
- Exported data includes `gk110_grctx_pack_hub`, `gk110_grctx_pack_gpc_0`, `gk110_grctx_pack_gpc_1`, `gk110_grctx_pack_tpc`, `gk110_grctx_pack_ppc`, `gk110_grctx_pack_icmd`, `gk110_grctx_pack_mthd`, and selected init arrays reused by later GK/GM files.
- `gk110_grctx_generate_r419eb0()` masks bit 12 into register `0x419eb0`.
- `gk110_grctx_generate_r419f78()` clears bit 3 in register `0x419f78` so fp helper invocation loads remain enabled.
- `gk110_grctx` wires common callbacks such as `gf100_grctx_generate_main`, `gk104_grctx_generate_bundle`, `gk104_grctx_generate_pagepool`, and GK110-specific pack tables.

## Control Flow
The file itself does not run a standalone algorithm. At runtime, the GR engine selects `gk110_grctx`; the common `gf100_grctx_generate_main` callback consumes the pack tables and generation hooks. The control path is table-driven: hub/GPC/TPC/PPC/method/init-command packs are iterated by shared code, while register hooks like `.r419eb0` and `.r419f78` perform direct `nvkm_mask()` writes during context generation.

## Dependencies
- Includes only `ctxgf100.h`, which supplies `gf100_gr_init`, `gf100_gr_pack`, `gf100_grctx_func`, register patch helpers, and declarations for shared generation functions.
- Depends on shared GF100/GF117/GK104 helpers named in `gk110_grctx`.
- Uses `nvkm_mask()` through helper callbacks and reaches the device via `gr->base.engine.subdev.device`.

## Integration Points
- `gk110_grctx` is the external integration object for GK110 GR setup.
- Several table symbols are intentionally non-static and are reused by GK110B/GK208 and related context variants.
- The `.bundle_*`, `.pagepool_size`, `.attrib_*`, `.alpha_*`, and `.rop_mapping` fields provide sizing and callback contracts for channel context allocation and patching.

## Risks
- Most behavior is encoded as opaque register constants; incorrect values can cause context-switch failures, rendering hangs, or silent GPU state corruption.
- Shared exported tables make local edits risky for derivative chips that import GK110 blocks.
- The register hooks modify narrowly documented bits; `0x419f78` specifically has a functional comment, so changing it may break helper-invocation behavior.

## Test/Build Signals
- Build coverage should ensure all referenced shared functions and exported pack symbols resolve.
- Runtime validation requires successful GR context creation and channel switching on GK110-class hardware.
- Useful failure signals are PGRAPH init errors, context-switch timeouts, or method/bundle/pagepool allocation mismatches tied to the sizes in `gk110_grctx`.
