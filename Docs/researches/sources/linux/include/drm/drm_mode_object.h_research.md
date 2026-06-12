# Research: sources/linux/include/drm/drm_mode_object.h

## Purpose
`drm_mode_object.h` declares the base object and property storage used by userspace-visible KMS objects. It provides common IDs, object types, optional refcounting, property attachment/value APIs, lookup, and lease-requirement checks.

## Important APIs/Data Structures
- `struct drm_mode_object` stores userspace ID, object type, property storage, kref, and optional free callback for dynamic-lifetime objects.
- `struct drm_object_properties` stores up to `DRM_OBJECT_MAX_PROPERTY` property pointers and parallel values.
- `DRM_ENUM_NAME_FN()` generates enum-to-name helper functions from DRM enum lists.
- APIs include `drm_mode_object_find()`, `drm_mode_object_get()`, `drm_mode_object_put()`, property set/get/default/immutable get helpers, `drm_object_attach_property()`, and `drm_mode_object_lease_required()`.

## Control Flow
KMS objects are registered with IDs and optional dynamic lifetime. Drivers attach properties before userspace visibility. Legacy mutable values can be stored in the object's property arrays; atomic drivers generally decode mutable properties into object state instead. Userspace ID lookup goes through `drm_mode_object_find()`, with file and type context, and lease requirements can be checked per object type.

## Dependencies
The header includes Linux kref and `drm_lease.h`, and forward-declares DRM property, property storage, device, and file types.

## Integration Points
It underpins CRTCs, planes, connectors, framebuffers, property blobs, and other KMS objects. It integrates with DRM leasing, property ioctls, IDR storage in `drm_mode_config`, and atomic state get/set property hooks.

## Risks
The fixed property array allows at most 64 properties per object. If DRM ever dynamically destroys properties before mode-config cleanup, property detachment would need stronger handling to avoid dangling pointers. Atomic drivers should not use direct property value helpers for mutable properties, or state can diverge from the atomic state model.

## Test/Build Signals
Tests should cover ID lookup by type and file lease, refcounted get/put/free callback behavior, property attachment limits, immutable/default value reads, legacy mutable property set/get, and lease-required object type classification.
