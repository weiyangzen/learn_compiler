# Research: sources/linux/include/linux/greybus/greybus_manifest.h

## Purpose
This header defines the packed Greybus manifest wire format that describes interfaces, strings, bundles, and CPorts.

## Important APIs/Data Structures
Enums define descriptor types, protocol IDs, bundle class types, and interface feature bits. Packed structures describe string, interface, bundle, CPort, descriptor header, descriptor union, manifest header, and full manifest with flexible descriptor array.

## Control Flow
Control protocol code retrieves a manifest blob from an interface. Manifest parsing walks `greybus_manifest.descriptors`, interprets each descriptor by type, creates bundles, associates CPorts with bundle IDs, and stores string/interface metadata.

## Dependencies
The header depends only on bit helpers and fixed-width Linux types, using little-endian fields for on-wire values.

## Integration Points
`manifest.h` declares the parser that consumes these layouts. Bundle, interface, and connection setup depends on descriptor class/protocol/CPort values defined here.

## Risks
Descriptors are packed and variable-length, so parsers must validate size, alignment, descriptor type, and flexible string/data lengths. Strings are not NUL-terminated and are padded to 4-byte boundaries.

## Test/Build Signals
Build signals include Greybus manifest parser users. Runtime signals include successful parsing of valid manifests, rejection of malformed descriptor sizes/types, correct string extraction, and CPort-to-bundle mapping.
