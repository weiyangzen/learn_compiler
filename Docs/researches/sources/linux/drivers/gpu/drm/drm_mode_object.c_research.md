# Research: sources/linux/drivers/gpu/drm/drm_mode_object.c

## Purpose

This file manages DRM mode object IDs, lookup, optional reference counting, leasing checks, property attachment and retrieval, and the generic get/set property ioctls for CRTCs, connectors, planes, and other KMS objects. It is the bridge between userspace object IDs and in-kernel mode-setting objects.

## Important APIs/Data Structures

- `struct drm_mode_object` stores the userspace-visible ID, object type, optional `kref`, free callback, and attached properties.
- ID allocation and registration use `__drm_mode_object_add()`, `drm_mode_object_add()`, `drm_mode_object_register()`, and `drm_mode_object_unregister()`.
- Lookup and lifetime helpers include `__drm_mode_object_find()`, `drm_mode_object_find()`, `drm_mode_object_get()`, and `drm_mode_object_put()`.
- Property helpers include `drm_object_attach_property()`, `drm_object_property_set_value()`, `drm_object_property_get_value()`, `drm_object_property_get_default_value()`, `drm_object_immutable_property_get_value()`, and `drm_mode_obj_find_prop_id()`.
- Ioctl handlers are `drm_mode_obj_get_properties_ioctl()` and `drm_mode_obj_set_property_ioctl()`.
- Lease filtering is centralized in `drm_mode_object_lease_required()`.

## Control Flow

- `__drm_mode_object_add()` allocates an ID from `dev->mode_config.object_idr` while holding `idr_mutex`. It may insert either the object pointer or a placeholder, then records the ID, type, and optional refcount state under the same lock.
- `drm_mode_object_register()` replaces a placeholder IDR entry with the real object pointer. `drm_mode_object_unregister()` removes the ID once and clears `object->id` to avoid duplicate removal.
- `__drm_mode_object_find()` looks up by ID, filters by requested type, verifies the ID still matches the object, enforces lease ownership for CRTCs/connectors/planes, and takes a reference for refcounted objects only if the refcount is nonzero.
- Property attachment appends a property and initial value to the object's fixed-size property array, warning if callers attach properties after userspace registration or exceed `DRM_OBJECT_MAX_PROPERTY`.
- Property reads use atomic callbacks for mutable properties on atomic drivers, while immutable/read-only values are served from the object's stored property array.
- The get-properties ioctl locks all modeset state, finds the object, filters atomic-only and plane color-pipeline properties based on file capabilities, copies property IDs and values to userspace, and returns the total count.
- The set-property ioctl finds the object and property, then chooses either a legacy path that validates references and calls object-specific set callbacks under all modeset locks, or an atomic path that creates an atomic state, sets one property, commits, and retries on `-EDEADLK`.

## Dependencies

- DRM atomic helpers provide atomic property get/set and commit behavior.
- DRM lease helpers filter object visibility by file lease.
- DRM property helpers validate object/blob/range values and manage temporary references.
- Linux IDR, mutex, kref, and user-copy primitives provide ID storage, synchronization, refcounting, and ioctl copying.
- Internal CRTC helpers implement legacy connector, CRTC, and plane property setters.

## Integration Points

- Every KMS object that is visible through userspace IDs depends on this file for ID allocation and lookup.
- Userspace property ioctls for CRTC, plane, and connector state flow through these generic handlers.
- Atomic drivers depend on `drm_atomic_get_property()`, `drm_atomic_set_property()`, and `drm_atomic_commit()` integration for mutable properties.
- Legacy drivers depend on the stored property values and legacy set callbacks to keep software-visible property state synchronized.
- Leasing integrates here so unleased clients cannot look up or mutate leased CRTCs, connectors, or planes.

## Risks

- Properties are stored in a fixed-size array. Exceeding `DRM_OBJECT_MAX_PROPERTY` only warns and skips the attachment, which can silently remove a userspace-visible property from an object.
- Mutable property reads on atomic drivers bypass stored values and depend on correct `atomic_get_property` implementations.
- The atomic set path must handle `-EDEADLK` by clearing state, backing off, and retrying; missing that pattern in related code can deadlock.
- `drm_mode_object_unregister()` is not a full lifetime mechanism for refcounted objects; callers must pair references and free callbacks correctly.
- Lease filtering happens during lookup, so code that bypasses this lookup path can accidentally expose objects to the wrong file.

## Test/Build Signals

- Build coverage comes from exported object lookup/ref/property helpers and test-only exports for object add and property lookup.
- Ioctl tests should verify missing object IDs, wrong object types, unleased objects, short property arrays, invalid property IDs, and both legacy and atomic set paths.
- Atomic tests should exercise `-EDEADLK` retry behavior and mutable property reads through driver callbacks.
- Property attachment tests should watch for late-attachment WARNs and fixed-array overflow warnings.
- Refcounted object tests should verify that lookup fails once the object refcount reaches zero and that `drm_mode_object_put()` invokes the configured free callback.
