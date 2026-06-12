# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/device/acpi.h

## Purpose
This header declares the ACPI lifecycle hooks used by the NVKM device core.

## Important APIs/Data Structures
- `nvkm_acpi_init(struct nvkm_device *)` registers ACPI notification handling.
- `nvkm_acpi_fini(struct nvkm_device *)` unregisters it.
- `struct nvkm_device` is forward-declared to avoid pulling in full device internals.

## Control Flow
The header has no runtime control flow. It establishes the interface that `base.c` calls during device init/fini.

## Dependencies
It includes `<core/os.h>`, which supplies OS/kernel integration types needed by the implementation side.

## Integration Points
`acpi.c` defines the declared functions. `base.c` uses them to bracket the active lifetime of a device. This keeps ACPI notification setup separate from the main device constructor.

## Risks
The API is intentionally minimal. Any future ACPI state that needs more than a device pointer would require changing both declarations and call sites. Because implementations may be no-ops when ACPI is disabled, callers must not depend on side effects unconditionally.

## Test/Build Signals
Compilation verifies that `base.c` and `acpi.c` agree on the function signatures. Builds with `CONFIG_ACPI` disabled should still link because the implementation provides no-op behavior through preprocessor guards.
