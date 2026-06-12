# Research: sources/linux/include/linux/swab.h

## Purpose
This header wraps byte-swap helpers from the UAPI swab header and adds kernel inline array helpers for 16-bit, 32-bit, and 64-bit buffers.

## Important APIs/Data Structures
It maps public names such as `swab16`, `swab32`, `swab64`, `swahw32`, `swahb32`, pointer helpers, and in-place helpers to the corresponding `__swab*` implementations. It also defines `swab16_array()`, `swab32_array()`, and `swab64_array()`.

## Control Flow
The array helpers iterate over the requested word count and call the in-place scalar byte-swap helper on each element, advancing the typed pointer one element at a time.

## Dependencies
The header depends on `uapi/linux/swab.h`, which provides the actual scalar macros and inline functions. It uses integer typedefs such as `u16`, `u32`, and `u64` from the included UAPI path.

## Integration Points
It is included throughout kernel code that needs endian-neutral manipulation of scalar or array data. It is especially relevant for on-disk formats, device registers, protocol payloads, and legacy code using the shorter non-underscored helper names.

## Risks
The array helpers operate in place and assume properly aligned typed buffers for the target architecture. Passing byte counts instead of element counts would swap too much or too little data. The macros expose aliases, so name collisions or double definitions must be avoided by include guards.

## Test/Build Signals
Build signals are successful inclusion by endian-sensitive code. Runtime or unit signals include known-value byte-swap checks, array conversion checks over multiple elements, and sparse/build coverage on architectures with different endianness and alignment behavior.
