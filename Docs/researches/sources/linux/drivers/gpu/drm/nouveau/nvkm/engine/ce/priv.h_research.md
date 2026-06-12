# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/ce/priv.h

## Purpose
This private CE header shares copy-engine helper declarations across generation-specific CE implementation files.

## Important APIs/Data Structures
- `r535_ce_new()` declares the R535/GSP-backed CE constructor.
- `gt215_ce_intr()`, `gk104_ce_intr()`, and `gp100_ce_intr()` are shared interrupt handlers reused by multiple generations.
- `gv100_ce_cclass` is the common channel-class object function used by Volta and newer copy engines.
- GA100 lifecycle helpers (`ga100_ce_oneinit`, `ga100_ce_init`, `ga100_ce_fini`, `ga100_ce_nonstall`) are declared for reuse by GA102.
- `gb202_ce_grce_mask()` exposes a Blackwell-generation mask helper.

## Control Flow
The header contains declarations only. It controls compile-time coupling by allowing thin wrapper files to reuse common interrupt and lifecycle implementations without including each other directly.

## Dependencies
The header includes `<engine/ce.h>`, which provides the public CE engine types and supporting NVKM declarations.

## Integration Points
All listed CE C files include this header. The device chip table constructors ultimately rely on the functions declared here to share generation behavior across chips.

## Risks
Because it is private to the CE engine directory, declarations can easily encode cross-file assumptions. Changing a helper signature requires coordinated updates across all generation wrappers. Over-broad reuse can hide hardware differences between generations.

## Test/Build Signals
Compilation is the primary signal: stale declarations or missing definitions fail at compile/link time. Runtime coverage comes indirectly through each CE backend that consumes the declared helpers.
