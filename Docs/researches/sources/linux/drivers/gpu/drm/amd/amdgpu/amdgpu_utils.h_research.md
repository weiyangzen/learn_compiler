# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_utils.h

## Purpose
`amdgpu_utils.h` provides a generic two-bit capability attribute encoding helper. It lets a caller define an enum-backed capability class with bitmap storage and inline helpers for read-only, write-only, read-write, and invalid attributes.

## Important APIs/Data Structures
- `enum amdgpu_cap_attr` encodes `INVALID`, `RO`, `WO`, and `RW`.
- `AMDGPU_CAP_ATTR_BITS` fixes each capability to two bitmap bits.
- `DECLARE_ATTR_CAP_CLASS_HELPERS(NAME)` generates a bitmap-backed `struct NAME_caps`, start-offset helper, init, set, get, and `cap_is_ro/wo/rw` predicates.
- `DECLARE_ATTR_CAP_CLASS(NAME, LIST_MACRO)` generates both `enum NAME_cap_id` and the helper class from an X-macro capability list.

## Control Flow
Consumers define a capability list macro and call `DECLARE_ATTR_CAP_CLASS`. Generated setters validate the capability container, capability id, and two-bit attribute value before writing to the bitmap. Generated getters validate input and decode the two-bit field back into `enum amdgpu_cap_attr`.

## Dependencies
The header relies on kernel bitmap helpers such as `DECLARE_BITMAP`, `bitmap_zero`, `bitmap_write`, and `bitmap_read`, plus standard error constants like `-EINVAL` being available through surrounding kernel includes.

## Integration Points
`amdgpu_virt.h` uses this helper to declare `amdgpu_virt_caps` for virtualization capability attributes. The macro is reusable by other AMDGPU capability domains that need compact per-capability access metadata.

## Risks
The generated enum count and bitmap size depend on the X-macro list being well-formed. Since all helpers are static inline macros, compile errors can be noisy if a consumer lacks bitmap declarations or defines an invalid `NAME`. Attribute predicates return false on invalid input, which can hide caller bugs if errors are not checked through `attr_get`.

## Test/Build Signals
Compile-time expansion in consumers is the primary build signal. Functional tests can initialize a generated caps struct, set each attribute, read it back, and verify the predicate helpers. Boundary tests should cover null containers, out-of-range cap ids, and invalid attribute values.
