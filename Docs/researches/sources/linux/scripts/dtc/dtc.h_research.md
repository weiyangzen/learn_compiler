# Research: sources/linux/scripts/dtc/dtc.h

## Purpose
`dtc.h` is the central shared interface for the device tree compiler. It defines command-line globals, primitive types, data blobs, markers, live-tree structures, reserve entries, complete DT info, and declarations for parser, check, tree, blob, source, YAML, and filesystem modules.

## Important APIs/Data Structures
Core types include `cell_t`, `enum markertype`, `struct marker`, `struct data`, `struct label`, `struct property`, `struct node`, `struct reserve_info`, and `struct dt_info`. It declares traversal macros for labels, properties, children, and markers, plus helpers for endian loads, string tests, alignment, data manipulation, tree construction, node/property lookup, phandle management, checks, and serializers.

## Control Flow
This header has no runtime flow, but it defines the contracts used across DTC. Parser code builds `struct dt_info`; checks mutate and validate it; output backends serialize it; utility frontends and tree modules share the same declarations.

## Dependencies
It includes standard C headers, `libfdt_env.h`, `fdt.h`, and local `util.h`. It assumes libfdt integer types and conversion helpers are available.

## Integration Points
Nearly all DTC C sources include this header. It is the ABI within the DTC host program for live trees, markers, phandles, labels, source positions, and output formats.

## Risks
Because it centralizes shared structs, field changes have wide blast radius across parser actions, checks, serializers, and libfdt readers. Many APIs use manual allocation and linked lists. Some globals are mutable command options, so tests must reset process state between invocations if run in-process.

## Test/Build Signals
Signals are successful compilation of all DTC objects and consistent behavior across DTS, DTB, FS, and overlay paths. Structural tests should exercise every traversal macro, marker type, phandle format, and serializer declaration through real DTC commands.
