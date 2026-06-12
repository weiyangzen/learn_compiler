# Research: sources/linux/drivers/gpu/drm/amd/include/soc_v1_0_enum.h

## Purpose

`soc_v1_0_enum.h` is a small AMD DRM include header that names SoC v1.0 hardware enumeration values used by register programming code. It does not implement behavior; it provides stable symbolic constants for memory type selection and shader-memory alignment mode fields.

## Important APIs/data structures

- Include guard: `__SOC_V1_0_ENUM_H__`.
- `typedef enum MTYPE`: defines memory/cache policy encodings:
  - `MTYPE_NC = 0x00000000`
  - `MTYPE_RESERVED_1 = 0x00000001`
  - `MTYPE_RW = 0x00000002`
  - `MTYPE_UC = 0x00000003`
- `typedef enum SH_MEM_ALIGNMENT_MODE`: defines shader-memory alignment encodings:
  - `SH_MEM_ALIGNMENT_MODE_DWORD = 0x00000000`
  - `SH_MEM_ALIGNMENT_MODE_UNALIGNED = 0x00000001`

These are ABI-like numeric definitions. Callers are expected to place the constants into hardware register fields or firmware-visible packets that interpret the exact bit values.

## Control flow

There is no runtime control flow. The only preprocessing flow is the include guard, which prevents duplicate type definitions in translation units that include this header through multiple dependency paths.

## Dependencies

This header has no `#include` directives and does not depend on nonstandard types. It uses only C enum syntax and can be included by either C or C++ sources that accept the surrounding kernel/DRM build conventions.

## Integration points

- Integrates with AMDGPU register initialization and packet-building code that needs named SoC v1.0 memory-type or alignment constants.
- The numeric values likely correspond to SoC v1.0 register-field encodings; users should treat them as hardware contract values, not arbitrary software enum ordinals.
- The `MTYPE` names are generic enough that inclusion order matters if another header also declares an `MTYPE` type in the same namespace.

## Risks

- Changing any assigned value would silently alter hardware programming semantics.
- `MTYPE_RESERVED_1` documents a reserved encoding; code should avoid using it except when matching hardware documentation or preserving an existing value.
- The short, unprefixed typedef name `MTYPE` has collision risk in broad include scopes.
- Because the header has no compile-time assertions tying values to register masks, mistakes in consumers may only surface as GPU behavior changes.

## Test/build signals

- Build signal: successful compilation of AMDGPU code that includes this header confirms the guard and type declarations remain syntactically valid.
- Functional signal: GPU initialization paths that program SoC v1.0 memory properties should boot without register-programming regressions.
- Regression signal: warnings or errors about duplicate `MTYPE` definitions would indicate namespace/include-order conflict.
- No file-local tests are possible because the header exposes constants only.
