# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/hw_factory.c

## Purpose
Selects and initializes the correct per-generation GPIO hardware factory for a display core version.

## Important APIs/Data Structures
Exports `dal_hw_factory_init(struct hw_factory *factory, enum dce_version dce_version, enum dce_environment dce_environment)`. It dispatches to generation-specific `dal_hw_factory_*_init` functions.

## Control Flow
The function ignores `dce_environment`, switches on `dce_version`, calls the matching factory initializer, and returns true. Unsupported versions assert and return false. DCE6 cases are guarded by `CONFIG_DRM_AMD_DC_SI`.

## Dependencies
Includes GPIO types, `hw_factory.h`, and all listed generation-specific factory headers.

## Integration Points
Called by `dal_gpio_service_create` before any GPIO objects are opened, making it the factory side of version dispatch.

## Risks
Many DCN versions share a factory implementation; adding a new version requires choosing the correct closest factory and ensuring pin counts/register descriptors match hardware.

## Test/Build Signals
Build coverage validates all included factory prototypes. Runtime service creation for every supported version validates switch coverage.
