# Research: sources/linux/include/linux/greybus/manifest.h

## Purpose
This header declares the Greybus manifest parser entry point.

## Important APIs/Data Structures
`gb_manifest_parse(struct gb_interface *intf, void *data, size_t size)` consumes a manifest blob for a Greybus interface and returns whether parsing succeeded. `struct gb_interface` is forward-declared.

## Control Flow
After control protocol code fetches manifest data and size, interface setup calls `gb_manifest_parse()`. The parser interprets descriptors from `greybus_manifest.h`, populates interface metadata, creates bundles, and records CPort descriptors.

## Dependencies
The header itself depends only on Linux types; the implementation depends on Greybus manifest wire structures and interface/bundle creation code.

## Integration Points
It connects the control protocol retrieval path to device-model creation of Greybus bundles and connections.

## Risks
The parser must reject malformed sizes, invalid descriptor types, duplicate IDs, and CPorts referencing nonexistent bundles. The `void *data` blob is untrusted remote firmware data.

## Test/Build Signals
Build signals include the parser implementation and interface code. Runtime signals include successful parsing of valid manifests and graceful failure without partial leaks on malformed manifests.
