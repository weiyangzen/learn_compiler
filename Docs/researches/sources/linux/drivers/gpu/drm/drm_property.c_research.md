# Research: sources/linux/drivers/gpu/drm/drm_property.c

## Purpose

This file implements DRM modeset property creation, enumeration metadata, range/object/blob property validation, blob allocation and lifetime, and user ioctls for querying, creating, reading, and destroying property blobs.

## Important APIs/Data Structures

Core data structures are `struct drm_property`, `struct drm_property_enum`, `struct drm_property_blob`, and the mode-config property and blob lists. Property flags distinguish enum, bitmask, range, signed range, object, blob, immutable, and atomic properties.

Important exported APIs include `drm_property_create()`, `drm_property_create_enum()`, `drm_property_create_bitmask()`, `drm_property_create_range()`, `drm_property_create_signed_range()`, `drm_property_create_object()`, `drm_property_create_bool()`, `drm_property_add_enum()`, `drm_property_destroy()`, `drm_property_create_blob()`, `drm_property_blob_get()`, `drm_property_blob_put()`, `drm_property_lookup_blob()`, `drm_property_replace_global_blob()`, `drm_property_replace_blob()`, `drm_property_replace_blob_from_id()`, `drm_property_change_valid_get()`, and `drm_property_change_valid_put()`.

## Control Flow

Property creation validates flags and name length, allocates value storage, registers a mode object, initializes enum lists, copies the name, and links into `mode_config.property_list`. Enum and bitmask helpers create the base property and populate enum metadata.

Blob creation allocates a single object containing header and data, registers it as a refcounted mode object with `drm_property_free_blob()` as the release callback, and links it into the global blob list under `blob_lock`. User-created blobs are additionally linked into `file_priv->blobs` so destroy ioctl can enforce ownership.

## Dependencies

The file depends on DRM mode object registration, modeset feature checks, user-copy helpers, mode-config blob locking, DRM file-private blob lists, and property helper functions declared in DRM headers.

## Integration Points

DRM object property attachment and atomic state validation use these property definitions and value validators. Userspace queries property metadata through `drm_mode_getproperty_ioctl()`, blob contents through `drm_mode_getblob_ioctl()`, and creates/destroys user blobs for atomic properties through create/destroy blob ioctls.

## Risks

Property flag combinations are strictly validated; invalid legacy/extended type mixes fail early. Blob IDs are refcounted mode objects, so every lookup reference must be released. `drm_property_replace_global_blob()` assumes caller-side locking for the pointer being replaced. User blob destruction requires file ownership, but global blob lookup can find blobs created elsewhere.

## Test/Build Signals

Build signals include exported property helper symbols and modeset ioctl references. Runtime tests should cover invalid property flags, enum duplicate rejection, bitmask value limits, blob length limits, create/get/destroy blob ioctls, property value validation for ranges/object/blob references, and refcount cleanup on file close.
