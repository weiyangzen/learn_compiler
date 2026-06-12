# Research: sources/linux/drivers/gpu/drm/nouveau/nvif/object.c

## Purpose
Implements the generic client-side NVIF object ioctl, constructor/destructor, method, map/unmap, and supported-class query helpers.

## Important APIs/data structures
Exports `nvif_object_ctor()`, `nvif_object_dtor()`, `nvif_object_ioctl()`, `nvif_object_mthd()`, `nvif_object_map()`, `nvif_object_unmap()`, `nvif_object_sclass_get()`, and related handle helpers. It wraps `nvif_ioctl_*` payloads and `struct nvif_object` map/client fields.

## Control flow
Object construction initializes local fields, builds a NEW ioctl under the parent, copies returned data back, and sets the client on success. Method and map helpers build typed ioctl envelopes around caller data, using stack buffers for small requests. Destructor unmaps, sends DEL, and clears the client pointer.

## Dependencies
Depends on NVIF ioctl ABI structures, driver callbacks, memory allocation helpers, and client root object semantics.

## Integration points
This is the common transport for most NVIF wrappers in this subset: device, display, memory, MMU, VMM, events, connectors, outputs, and usermode.

## Risks
Size arithmetic must prevent overflow before flexible payload allocation. `object->priv` and `hack` handling cross the client/server boundary and must remain ABI-stable. Mapping can return either I/O handles or direct virtual addresses.

## Test/build signals
Build checks ioctl structure compatibility. Runtime signals are object create/delete nesting, method round trips with variable payloads, mapping/unmapping both IO and VA styles, and class discovery.
