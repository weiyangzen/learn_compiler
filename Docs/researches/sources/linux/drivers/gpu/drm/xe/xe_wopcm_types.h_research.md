# Research: sources/linux/drivers/gpu/drm/xe/xe_wopcm_types.h

## Purpose
Defines the Xe driver's WOPCM state container. It records the total WOPCM size and the GuC-accessible subregion chosen or discovered during initialization.

## Important APIs/Data Structures
`struct xe_wopcm` contains `u32 size` for overall protected memory and a nested `guc` region with `base` and `size`, both offsets/sizes in bytes.

## Control Flow
The header has no control flow. `xe_wopcm_init()` fills these fields after layout validation, and later GuC setup can read them as already-programmed state.

## Dependencies
The only dependency is `<linux/types.h>` for fixed-width integer types. The file is deliberately independent from full Xe GT, device, or firmware structures.

## Integration Points
`struct xe_wopcm` is embedded in Xe microcontroller/GT state and is exposed through `xe_wopcm.h`. The nested region is the handoff from layout calculation to MMIO register programming.

## Risks
The structure carries no validity flag, so consumers must rely on successful `xe_wopcm_init()` completion before using the fields. Zero values are meaningful as an uninitialized or failed state and are warned against in the implementation.

## Test/Build Signals
Build validation is simple type visibility. Runtime validation comes from users checking initialized nonzero `guc.base` and `guc.size` after `xe_wopcm_init()`.
