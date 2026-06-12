# Research: sources/linux/include/drm/drm_property.h

## Purpose
`drm_property.h` defines KMS property objects, property blobs, enum metadata, creation/destruction APIs, blob replacement helpers, and lookup helpers used by connectors, CRTCs, and planes.

## Important APIs/Data Structures
Core structures are `struct drm_property_enum`, `struct drm_property`, `struct drm_property_blob`, and `struct drm_prop_enum_list`. APIs include property creation for generic, enum, bitmask, unsigned range, signed range, object, and bool properties; enum value addition; destroy; blob create/lookup/replace/global replace/get/put; `drm_property_type_is()`; and `drm_property_find()`.

## Control Flow
Drivers create property definitions, attach them to mode objects elsewhere, and set object property values through KMS code. Blob properties store larger binary data in separate refcounted KMS objects. Atomic properties encode object state and are hidden from legacy userspace when flagged accordingly.

## Dependencies
The header depends on list handling, ctype, DRM mode objects, and UAPI mode property flags/names. It references DRM devices and file-private lookup through `drm_mode_object_find()`.

## Integration Points
Properties are the generic metadata and atomic-state transport for DRM connectors, CRTCs, and planes. Blob helpers are used for EDID, damage clips, mode blobs, and other larger state payloads.

## Risks
Property UAPI semantics are strict: enum and bitmask values, ranges, immutable flags, and atomic visibility must match userspace expectations. Blob replacement must handle expected size, element size, maximum size, and reference replacement correctly to avoid leaks or stale IDs.

## Test/Build Signals
Coverage should include creation for each property type, enum/bitmask decoding, range validation, blob lifetime and replacement, lookup by leased file, and atomic versus legacy property visibility.
