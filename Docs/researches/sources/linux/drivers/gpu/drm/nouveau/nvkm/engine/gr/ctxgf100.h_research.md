# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgf100.h

## Purpose
Defines the shared GF100-family graphics context-generation interface and declares reusable context packs and generation helpers for Fermi, Kepler, Maxwell, Pascal, Volta, Turing, and Ampere context files.

## Important APIs/Data Structures
`struct gf100_grctx_func` is the central context generator callback table. It includes callbacks for main generation, unknown generation steps, MMIO packs, indirect command and method packs, bundle/pagepool/attribute/unknown buffer programming, LTC patching, floorsweep programming, and many generation-specific register tweaks. The header declares `gf100_grctx_generate()`, base helper callbacks, and `extern const struct gf100_grctx_func` symbols for many generations.

## Control Flow
There is no executable control flow. The function table layout determines how `gf100_grctx_generate()` and `gf100_grctx_generate_main()` call generation-specific behavior. Context files populate this structure and reuse declared init packs and helper functions.

## Dependencies
Includes `gf100.h`, which provides GF100 GR structures, register-unit macros, topology fields, and init-pack types. It forward-declares or references context pack types such as `struct gf100_gr_pack` and `struct gf100_gr_init`.

## Integration Points
All listed context files in this subset include this header. It is the ABI between base GF100 context generation and derivative context sources such as `ctxgf104.c`, `ctxgf108.c`, `ctxgf117.c`, `ctxgk104.c`, and `ctxga102.c`.

## Risks
Adding, removing, or reordering fields in `struct gf100_grctx_func` affects every initializer. Many callbacks are optional, so callers must preserve null checks. Extern declarations for init packs create tight compile/link coupling among context files.

## Test/Build Signals
Build signals are strong: signature mismatches, missing extern definitions, or incomplete initializers surface during compilation/link. Runtime validation is indirect through successful context generation on every GPU family that provides a `gf100_grctx_func`.
