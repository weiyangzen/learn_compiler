# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvhw/ref/gh100/dev_therm.h

## Purpose
Defines GH100 thermal I2C scratch register fields used to expose scratch data and FSP boot-complete success/failure status.

## Important APIs/Data Structures
- Macro/register families: `NV_THERM_I2CS_SCRATCH`.
- Defines 6 non-guard macro entries in this header.

## Control Flow
Initialization code polls or reads `NV_THERM_I2CS_SCRATCH`, extracts the FSP boot-complete status field, and gates later firmware-dependent work on success/failure.

## Dependencies
- No direct includes.
- Intended to be included beside Nouveau register/push helpers such as `nvhw/drf.h` or class-specific push-buffer code that understands `lo:hi` field macros.

## Integration Points
- Integrated with GPU-family-specific initialization, firmware, memory-management, or engine code that targets `gh100` registers.
- Register/field families present: `NV_THERM_I2CS_SCRATCH`.
- Consumers typically combine these definitions with `nvhw/drf.h` and `nvkm_rd32`/`nvkm_wr32` accessors.

## Risks
Because this scratch register carries firmware status, stale field definitions can make the driver miss boot failures or continue before FSP is ready.

## Test/Build Signals
- Build signal: protected by an include guard.
- no standalone tests in the header; validation comes from successful Nouveau builds and hardware paths that exercise the generated register/class constants.
