# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/device/ctrl.h

## Purpose
This header defines the private NVKM control object wrapper and declares the control object class exported to the user-device layer.

## Important APIs/Data Structures
- `nvkm_control(p)` converts an embedded `struct nvkm_object` pointer to `struct nvkm_control`.
- `struct nvkm_control` contains the base object and a `struct nvkm_device *device`.
- `nvkm_control_oclass` declares the device object class for `NVIF_CLASS_CONTROL`.

## Control Flow
The header has no runtime control flow. It enables `ctrl.c` to define methods and `user.c` to expose the object class.

## Dependencies
It includes `<core/object.h>` for object infrastructure and relies on `struct nvkm_device` being visible from included headers or consumers.

## Integration Points
`ctrl.c` defines the object class and uses the container macro. `user.c` returns `nvkm_control_oclass` from child class enumeration after engine classes.

## Risks
The container macro assumes the object is embedded exactly as the first field of `struct nvkm_control`; changing the structure requires preserving that relationship. The header intentionally exposes a narrow interface, so new control methods should remain in `ctrl.c`.

## Test/Build Signals
Compilation validates object layout assumptions and external symbol declaration. Runtime coverage occurs when clients instantiate the control class and issue pstate methods.
