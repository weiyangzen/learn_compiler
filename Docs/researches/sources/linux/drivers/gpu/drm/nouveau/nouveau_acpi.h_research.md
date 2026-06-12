# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_acpi.h

## Purpose
This header exposes Nouveau ACPI/Optimus/v1 DSM helpers and ACPI video backlight wrappers to the DRM driver and backlight code, with stubbed definitions when ACPI support is disabled.

## Important APIs/Data Structures
- Data structures: `drm_device`, `drm_connector`.
- Functions/prototypes: `nouveau_is_optimus`, `nouveau_is_v1_dsm`, `nouveau_register_dsm_handler`, `nouveau_unregister_dsm_handler`, `nouveau_switcheroo_optimus_dsm`, `nouveau_acpi_video_backlight_use_native`, `nouveau_acpi_video_register_backlight`.
- Macros/constants: `__NOUVEAU_ACPI_H__`, `ROM_BIOS_PAGE`.

## Control Flow
The control flow is compile-time conditional: ACPI-enabled builds call the implementation in `nouveau_acpi.c`, while disabled builds return false/no-op defaults so callers can remain unconditional.

## Dependencies
- Includes: No direct `#include` directives; it relies on forward declarations and types supplied by includers..
- Type dependencies: Nouveau DRM client, connector, channel, and GEM state.

## Integration Points
Integrated by the matching Nouveau C implementation and by DRM call sites that need the declared helper functions or shared state.

## Risks
Risks are mostly interface drift between this header and its C implementation or callers.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Runtime validation comes indirectly through NVKM object/subdevice/device initialization and teardown paths.
