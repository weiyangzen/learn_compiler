# Research: sources/linux/drivers/gpu/drm/amd/include/atom-types.h

## Purpose

`atom-types.h` defines legacy AtomBIOS scalar type aliases in terms of kernel/fixed-width integer types and establishes the `ATOM_BIG_ENDIAN` compile-time setting. It helps older AtomBIOS headers use firmware-style names while still mapping to explicit-width C types.

The header is small but important because AtomBIOS table layouts depend on exact integer widths and predictable endian handling.

## Important APIs/Data Structures

The exported type aliases are:

`USHORT` as `uint16_t`, `ULONG` as `uint32_t`, and `UCHAR` as `uint8_t`.

The exported endian macro is `ATOM_BIG_ENDIAN`. If it has not already been defined, the header sets it to `1` when `__BIG_ENDIAN` is defined and to `0` otherwise.

There are no functions, structs, enums, or variables.

## Control Flow

The file has no runtime control flow. All behavior is compile-time preprocessing.

The include guard prevents repeated alias definitions. The nested `#ifndef ATOM_BIG_ENDIAN` allows build code or another header to override the endian setting before including this file; otherwise, the header derives the setting from `__BIG_ENDIAN`.

## Dependencies

The header depends on fixed-width integer types `uint16_t`, `uint32_t`, and `uint8_t` being visible before inclusion. It does not include the provider header itself.

It also depends on the build environment defining `__BIG_ENDIAN` when compiling for a big-endian target. If that platform macro is absent or differs, `ATOM_BIG_ENDIAN` may be wrong unless explicitly supplied.

## Integration Points

This header integrates with `atom.h`, AtomBIOS structure definitions, and parser code that still uses BIOS-era names such as `USHORT`, `ULONG`, and `UCHAR`. It provides a compatibility layer between firmware data declarations and Linux fixed-width integer conventions.

`ATOM_BIG_ENDIAN` is an integration point for parser code that needs to account for host byte order while interpreting little-endian firmware data.

## Risks

The aliases are only safe if the fixed-width integer types are already available. Including this header too early in an isolated context can fail compilation.

Endian detection is intentionally simple. A build environment that does not define `__BIG_ENDIAN` on a big-endian target would set `ATOM_BIG_ENDIAN` to `0`, which could break any code that relies on this macro for byte-order decisions.

The legacy aliases can obscure whether a value is firmware-endian data or a host-endian decoded value. Consumers should still use explicit conversion and parsing helpers for multi-byte BIOS fields.

## Test/Build Signals

Build signals include successful compilation of AtomBIOS headers and parser code after these aliases are visible. Cross-builds for big-endian and little-endian targets are the most relevant compile-time coverage.

Runtime validation comes indirectly from correct AtomBIOS parsing on systems with different host byte orders. Tests or known-good BIOS fixtures should confirm that table fields using `USHORT`, `ULONG`, and `UCHAR` retain the expected sizes and that endian-sensitive paths see the correct `ATOM_BIG_ENDIAN` value.
