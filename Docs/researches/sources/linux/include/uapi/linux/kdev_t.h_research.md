# Research: sources/linux/include/uapi/linux/kdev_t.h

## Purpose
`kdev_t.h` defines legacy device-number helper macros for extracting and constructing major/minor device numbers in UAPI code.

## Important APIs/Data Structures
The header defines `MAJOR(dev)`, `MINOR(dev)`, and `MKDEV(ma, mi)` using the old 8-bit minor layout: major in bits above 8 and minor in the low 8 bits. No structures are declared.

## Control Flow
Consumers call `MAJOR` and `MINOR` to decode a device number or `MKDEV` to create one for legacy APIs and compatibility paths.

## Dependencies
The header has no include dependencies.

## Integration Points
It integrates with legacy device-node code, compatibility tooling, and UAPI consumers that still expect the historical compact major/minor encoding.

## Risks
Modern Linux device numbers support wider major/minor fields elsewhere, so these macros are not a universal encoding. Using them for modern `dev_t` values can truncate or misinterpret minors above 255.

## Test/Build Signals
Build tests should verify macro availability. Runtime or unit tests should only use these helpers for legacy-compatible values and compare against modern device-number helpers where applicable.
