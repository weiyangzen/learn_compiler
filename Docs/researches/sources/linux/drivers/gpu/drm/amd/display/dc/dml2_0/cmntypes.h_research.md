# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/cmntypes.h

## Purpose

`cmntypes.h` provides common scalar, pointer, and color type aliases for the DML2 code area. It centralizes short names such as `uint8`, `int32`, `pvoid`, and `rgba_t`, allowing source files in this subtree to use legacy AMD-style common types without redefining them locally.

## Important APIs/Data Structures

- The include guard is `__CMNTYPES_H__`, preventing duplicate typedef definitions during repeated inclusion.
- Integer aliases include signed `int8`, `int16`, `int32`, and `int64`, plus unsigned `uint8`, `uint16`, `uint32`, and `uint64`.
- Pointer aliases include `pint8`, `pint16`, `pint32`, `pint64`, `puint8`, `puint16`, `puint32`, `puint64`, `pvoid`, `pchar`, `const_pvoid`, and `const_pchar`.
- Convenience aliases include `ulong`, `uchar`, and `uint`.
- `rgba_t` is a struct with four `uint8` channels ordered as `a`, `r`, `g`, and `b`.
- `gen_color_t` is a struct with four `uint8` channels ordered as `blue`, `green`, `red`, and `alpha`.
- `gen_color_u` overlays a `uint32 val` with a `gen_color_t f` field, giving callers a way to treat a packed 32-bit color as either a raw value or named byte channels.
- A disabled `#if 0` block documents possible `uintfloat32` and `uintfloat64` bit-overlay unions and an `UNREFERENCED_PARAMETER` macro, but none of those declarations are active.

## Control Flow

This header has no runtime control flow. Its preprocessing flow starts with the include guard, then conditionally defines `uint` for a narrow GNU C version case before defining the fixed-width-style integer aliases, pointer aliases, and color structures. The disabled block is skipped by the preprocessor.

## Dependencies

The file does not include other headers. It assumes the compiler accepts `signed int64` and `unsigned uint64` as valid type declarations in the active build environment, meaning the underlying build must provide `int64` and `uint64` as recognized base type names or compiler extensions before these typedefs are parsed.

It also depends on GNU C preprocessor macros for the conditional `__GNUC__`, `__GNUC_MINOR__` check, though the typedefs outside that conditional are intended to be compiler-independent within the supported kernel build.

## Integration Points

This header is integrated by C files that need DML2 common aliases and packed color representations. The DML2 makefile adds `dc/dml2_0` to `subdir-ccflags-y`, making this header available to sources compiled in that subtree. Because it defines very broad names such as `uint`, `ulong`, and `uchar`, it acts as a compatibility layer for code written with those aliases.

The color structures are likely consumed at interfaces where display code needs byte-addressable color channels while also preserving a packed 32-bit representation through `gen_color_u`.

## Risks

The type names are broad and can collide with definitions from kernel headers, compiler headers, or other compatibility headers. `uint` is especially risky because it is conditionally defined for one GNU C version range and then unconditionally defined again later in the file.

The `int64` and `uint64` typedefs are unusual because they use `signed int64` and `unsigned uint64` rather than standard C base types such as `long long` or kernel types such as `s64` and `u64`. If no prior type or compiler extension provides `int64` and `uint64`, this header will fail to compile.

The pointer typedefs obscure constness and pointee type details at call sites. This can make API review harder when these aliases cross file boundaries.

The packed color union has byte-order sensitivity. The relationship between `gen_color_u.val` and `gen_color_t` channel fields depends on target endianness and struct layout assumptions, so callers must not assume a portable integer encoding without verifying the build target's representation.

## Test/Build Signals

A successful DML2 build that includes this header is the primary signal that the aliases do not collide with the active compiler and kernel header environment. Compile failures around `uint`, `int64`, or `uint64` would indicate type definition conflicts or missing base type support.

Additional useful signals are warnings or errors from files that initialize `rgba_t`, `gen_color_t`, or `gen_color_u`, especially if packed color values are compared against byte-channel fields. Cross-architecture builds are relevant because `gen_color_u` can expose endian-dependent behavior.
