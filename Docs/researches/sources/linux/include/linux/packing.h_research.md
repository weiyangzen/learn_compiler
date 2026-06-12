# Research: sources/linux/include/linux/packing.h

## Purpose
Defines generic bitfield packing and unpacking helpers for mapping logical fields into byte buffers with hardware-specific bit and word ordering quirks.

## Important APIs/data structures
It defines packed-field descriptor structs for `u8` and `u16`, `PACKED_FIELD`, validation macros, quirk flags (`QUIRK_MSB_ON_THE_RIGHT`, `QUIRK_LITTLE_ENDIAN`, `QUIRK_LSW32_IS_FIRST`), `enum packing_op`, and public `pack_fields` / `unpack_fields` wrappers.

## Control flow
Callers describe non-overlapping fields with start/end bits and struct members, validate the field list, then pack host-structure values into a byte buffer or unpack a byte buffer into structure fields while applying quirk-specific ordering.

## Dependencies
Depends on bit helpers, byte buffers, `typeof`, compile-time checks, and a backing implementation for generic packing operations.

## Integration points
Integrates network/PHY/switch/hardware drivers with register or descriptor layouts that do not match native C bitfield ordering.

## Risks
Field overlap, wrong buffer length, or wrong quirk selection silently corrupts hardware-visible data if validation is bypassed. C bitfields should not be substituted for these explicit layouts.

## Test/build signals
Build signals include validation macro failures for bad field lists. Runtime signals include packed bytes matching hardware documentation and round-trip pack/unpack tests.
