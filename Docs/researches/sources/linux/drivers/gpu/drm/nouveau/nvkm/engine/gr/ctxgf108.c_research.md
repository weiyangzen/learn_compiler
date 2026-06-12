# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgf108.c

## Purpose
Defines GF108-specific graphics context initialization packs and callbacks. It adapts the GF100 generator for GF108 by changing ICMD/MTHD/hub/GPC/TPC packs, adding alpha buffer handling, and setting several hardware enable bits during generation.

## Important APIs/Data Structures
Exports `gf108_grctx`, `gf108_grctx_init_9097_0`, `gf108_grctx_init_gpm_0`, `gf108_grctx_init_pe_0`, `gf108_grctx_init_wwdx_0`, `gf108_grctx_init_tpccs_0`, `gf108_grctx_generate_attrib()`, and `gf108_grctx_generate_unkn()`. Local packs select GF108-specific ICMD, MTHD, hub, GPC, and TPC init tables.

## Control Flow
The shared context generator processes the GF108 packs and invokes `gf108_grctx_generate_attrib()` to program beta/alpha attribute allocation per TPC. The unknown callback sets bits in registers such as `0x418c6c`, `0x41980c`, `0x419814`, `0x4064c0`, `0x405800`, and `0x419c00`. Other flow is inherited from GF100.

## Dependencies
Depends on `ctxgf100.h` and framebuffer definitions. It reuses GF100 helpers for main generation, bundle/pagepool/attribute buffer setup, SM/TPC ID programming, ROP mapping, alpha/beta tables, max-way eviction, and final register patching.

## Integration Points
`gf108_grctx` is consumed by the GF108 GR engine. Several GF108 init tables and callbacks are reused by later GF119/GF117 context definitions, making this file both a chipset implementation and a provider of shared derivative pieces.

## Risks
Attribute alpha/beta offsets are computed from topology and per-generation maximums; incorrect counts can overlap context buffer regions. Register mask bits in `gf108_grctx_generate_unkn()` are undocumented and hardware-sensitive. Large local tables must match GF108 class/register expectations.

## Test/Build Signals
Build requires GF100 base helpers and exported arrays used by later files. Runtime signals include successful GF108 context generation, correct alpha/beta attribute behavior, and no context-switch or shader failures on GF108-family hardware.
