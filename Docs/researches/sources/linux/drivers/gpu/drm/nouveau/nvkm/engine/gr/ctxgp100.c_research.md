# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgp100.c

## Purpose
`ctxgp100.c` defines the Pascal GP100 context helpers and function table. It extends Maxwell context generation with GP100 pagepool programming, new attribute layout and attribute-CB sizing, and a GP100-specific SMID packing scheme.

## Important APIs/Data Structures
- `gp100_grctx_generate_pagepool()` patches pagepool addresses into both `0x40800c/0x408010` and `0x419004/0x419008`.
- `gp100_grctx_generate_attrib()` lays out alpha and attribute regions per GPC/PPC and patches PPC/GPC register offsets.
- `gp100_grctx_generate_attrib_cb()` calls the GM107 attribute CB helper, then patches `0x419b00` and `0x419b04`.
- `gp100_grctx_generate_attrib_cb_size()` computes the required context buffer size from alpha maximums and per-PPC attribute maximums, aligned to 128 bytes.
- `gp100_grctx_generate_smid_config()` packs SM distribution and per-GPC/per-TPC mappings into registers starting at `0x405b60` and `0x405ba0`.
- `gp100_grctx` is the exported `gf100_grctx_func`.

## Control Flow
The shared main generator calls GP100 callbacks for pagepool, attribute CB, attribute layout, and SMID config. Attribute generation first writes global alpha/attribute limits, then iterates GPCs and PPCs, skips disabled PPCs, computes alpha and attribute byte offsets, patches PPC unit registers, and advances offsets for the next PPC.

## Dependencies
- Includes `ctxgf100.h` and `<subdev/fb.h>`.
- Reuses GM107 bundle generation, GM200 distribution skip/TPC mask/register hooks, GK104 GPC/TPC count logic, GF117 ROP mapping, and GM107 SM-ID helper.
- Uses `PPC_UNIT`, `gf100_grctx_patch_wr32`, `DIV_ROUND_UP`, and direct `nvkm_wr32()`.

## Integration Points
- `gp100_grctx_generate_pagepool`, `gp100_grctx_generate_attrib_cb`, `gp100_grctx_generate_smid_config`, and sizing patterns are reused by later Pascal files.
- `gp100_grctx` sets GP100 sizing values: bundle token limit `0x1080`, pagepool size `0x20000`, attribute max `0x660`, and alpha max `0xc00`.
- Attribute layout is coupled to `gr->func->ppc_nr`, `gr->ppc_tpc_max`, and active PPC masks.

## Risks
- The attribute buffer size and layout must agree exactly; a mismatch can make context patches point into overlapping or unallocated memory.
- `gpcs[16]` in SMID config assumes the product of GPC index and TPC grouping fits this layout.
- Pagepool address shifts differ from older generations, so address alignment and size handling are critical.

## Test/Build Signals
- Build should confirm GP100 helper symbols remain visible to later Pascal files.
- Runtime should validate context creation with large GP100 topologies, attribute-heavy workloads, and multiple context switches.
- Failures may appear as attribute CB memory corruption, SM scheduling problems, or pagepool faults.
