# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_wopcm.h

## Purpose
`intel_wopcm.h` defines the WOPCM layout state stored by the GT and declares initialization/accessor helpers for the GuC WOPCM region.

## Important APIs/data structures
- `struct intel_wopcm` stores total WOPCM size and a nested GuC region with `base` and `size`.
- `intel_wopcm_guc_base()` returns the GuC WOPCM base, or zero when GuC is absent/not in use.
- `intel_wopcm_guc_size()` returns the GuC WOPCM size, or zero when GuC is absent/not in use.
- `intel_wopcm_init_early()` and `intel_wopcm_init()` perform total-size setup and region partitioning.

## Control flow
The header only provides simple inline accessors. Initialization flow is implemented in `intel_wopcm.c`.

## Dependencies
It includes Linux types. The implementation treats `struct intel_wopcm` as embedded in `struct intel_gt`.

## Integration points
GT UC initialization and firmware loading consume the GuC WOPCM base/size through this API. The data also reflects prelocked firmware/BIOS WOPCM register layouts when i915 cannot program them.

## Risks
The accessors return raw stored values without validation. Callers must ensure `intel_wopcm_init_early()` and `intel_wopcm_init()` have run and that GuC firmware is actually present before relying on nonzero values.

## Test/build signals
There are no local tests. Build coverage comes from GT UC and firmware upload code that includes the header.
