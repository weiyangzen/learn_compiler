# Research: sources/linux/drivers/gpu/drm/amd/display/include/grph_object_id.h

## Purpose
Provides compact graphics object identifiers for GPUs, encoders, connectors, controllers, clock sources, audio blocks, and engines. It wraps ATOM BIOS-style object identity in a small driver-friendly representation.

## Important APIs/data structures
Defines object type, enum ID, generic/controller/clock/encoder/connector/audio/engine IDs, transmitter color depth, DP alt mode, and `struct graphics_object_id`. Inline helpers initialize IDs, pack them to a 32-bit integer, extract typed IDs, compare IDs, and test whether connectors support analog output.

## Control flow
Inline accessors are simple type checks followed by casts to the requested enum, returning unknown/undefined values if the object type mismatches. Packing relies on the documented bitfield memory layout.

## Dependencies
Intentionally has no includes and is designed to stay simple: no debug messages, asserts, or extra data members.

## Integration points
Used by BIOS parser, resource construction, connector/encoder matching, clock source lookup, and board layout structures. The object ID format forms a small ABI between many display subsystems.

## Risks
The `dal_graphics_object_id_to_uint()` helper assumes bit placement and enum width. Adding fields or changing bit widths would break packed IDs. Typed accessors silently return unknown values on wrong type, so caller validation matters.

## Test/build signals
Builds should catch missing enum users. Runtime checks should verify object IDs parsed from BIOS map to expected connectors, encoders, controllers, and engines, including analog-capable DVI-I/VGA cases.
