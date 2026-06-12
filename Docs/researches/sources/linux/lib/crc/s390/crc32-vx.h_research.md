# Research: sources/linux/lib/crc/s390/crc32-vx.h

## Purpose
Declares s390 vector-extension CRC32 helper functions implemented by the VX C/inline-assembly files.

## Important APIs/Data Structures
- Declares `crc32_be_vgfm_16()`, `crc32_le_vgfm_16()`, and `crc32c_le_vgfm_16()`.
- Uses fixed `u32` CRC return values and byte-buffer pointers.

## Control Flow
The header has no runtime control flow. It provides the prototypes consumed by `s390/crc32.h`, whose macro-generated dispatch functions call these helpers after alignment and feature checks.

## Dependencies
Depends on `<linux/types.h>` and matching implementations in `crc32be-vx.c` and `crc32le-vx.c`.

## Integration Points
Shared declaration boundary between the s390 CRC32 dispatch header and the VX implementations.

## Risks
Prototype mismatches would surface as build or ABI-level calling errors inside the composite CRC32 object. The `_16` suffix reflects alignment/block assumptions that callers must honor.

## Test/Build Signals
Build signal is s390 optimized CRC32 linkage without missing VX symbols. Runtime signal is KUnit CRC32 LE, BE, and CRC32C success on VX-capable systems.
