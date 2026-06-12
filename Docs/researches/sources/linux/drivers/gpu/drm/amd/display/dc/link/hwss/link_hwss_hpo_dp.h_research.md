# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_hpo_dp.h

## Purpose
Declares the HPO DP HWSS API used by DP 2.0 link programming and by retimer-specialized HPO variants.

## Important APIs/Data Structures
- Declares HPO throttled VCP, hblank minimum width, stream setup/reset/attribute, link output enable/disable, allocation table, audio, vtable getter, and availability predicate functions.
- Includes `link_hwss.h` and `link_service.h`.

## Control Flow
- No runtime control flow. It defines callable entry points implemented in `link_hwss_hpo_dp.c`.

## Dependencies
- Requires HPO stream/link encoder and link resource structures from AMD DC headers.
- Shared by HPO retimer code, so the exported helper set is broader than just the base vtable getter.

## Integration Points
- DPMS and HWSS selection code use the getter/predicate.
- Retimer implementation calls base HPO helpers and swaps in retimer-specific DP test pattern/lane/output functions.

## Risks
- The duplicated prototype for `set_hpo_dp_hblank_min_symbol_width` is harmless to C compilation but increases risk of divergent edits.
- Public exposure of low-level functions means callers must respect HPO-only resource preconditions.

## Test/Build Signals
- Compile success confirms prototype consistency with HPO DP and HPO retimer implementations.
- Functional validation should cover 128b/132b DP paths and HPO audio/payload hooks.
