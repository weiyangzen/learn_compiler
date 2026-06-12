# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgp107.c

## Purpose
`ctxgp107.c` defines the Pascal GP107 context function table. Like GP104, it is a composition file that reuses GP100/GP102/GM200/GM107/GK104 helpers but supplies GP107-specific token and attribute sizing values.

## Important APIs/Data Structures
- `gp107_grctx` is the exported `gf100_grctx_func`.
- It reuses GP102 attribute layout and attribute-CB size calculation with GP100 attribute-CB address programming.
- It sets `bundle_token_limit = 0x300`, `attrib_nr_max = 0x15de`, `attrib_nr = 0x540`, `alpha_nr_max = 0xc00`, `alpha_nr = 0x800`, and `gfxp_nr = 0xe94`.
- Other fields delegate to GM107 bundle, GP100 pagepool, GM200 topology/register helpers, GK104 GPC/TPC count, and GF117 ROP mapping.

## Control Flow
The common main generator drives all work through the function table. GP107-specific behavior is primarily data-driven through the sizing constants consumed by `gp102_grctx_generate_attrib_cb_size()` and `gp102_grctx_generate_attrib()`.

## Dependencies
- Includes `ctxgf100.h` and `<subdev/fb.h>`.
- Depends on GP102 attribute helpers, GP100 pagepool/CB/SMID helpers, GM200 topology helpers, and shared GF/GK helpers.
- No local direct MMIO helper functions are defined.

## Integration Points
- `gp107_grctx` is the chip-level context contract for GP107 GR setup.
- Its large `attrib_nr_max` and distinct `gfxp_nr` tune the shared Pascal attribute layout for this smaller GPU family.
- It omits the GP102-only `.r408840` hook.

## Risks
- This file's correctness is mostly in constants; a wrong `attrib_nr_max` or `gfxp_nr` can cause context buffer layout bugs despite no local algorithm changes.
- The low bundle token limit may expose workloads or tests that assume GP102/GP104 limits.
- Because it shares helper code with larger Pascal chips, topology edge cases on smaller GP107 configurations need dedicated validation.

## Test/Build Signals
- Build should catch unresolved helper references.
- Runtime validation should include GP107 context allocation, attribute-heavy draw workloads, and repeated context switches.
- Failure signals include context allocation underruns, bundle token issues, or PGRAPH faults during attribute restore.
