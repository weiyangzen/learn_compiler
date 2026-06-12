# Research: sources/linux/include/uapi/linux/qnxtypes.h

## Purpose
Provides QNX-specific fixed-width aliases and extent descriptors used by QNX filesystem UAPI headers.

## Important APIs/Data Structures
Defines QNX integer typedefs and `qnx4_xtnt_t`-style extent descriptors used by `qnx4_fs.h`.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 0 ioctl-style command encodings. Representative structs: none found in this header. Representative enums: none found in this header. Representative macros: `_QNX4TYPES_H`.

## Control Flow
QNX filesystem headers include these type aliases, then on-disk structures embed the extent and scalar types for parsing disk metadata.

## Dependencies
Includes Linux fixed-width type definitions through the UAPI include environment. Direct includes: `linux/types.h`. Include guard: `_QNX4TYPES_H`.

## Integration Points
Used primarily by the QNX4 filesystem layout header and code that parses QNX on-disk structures.

## Risks
The type aliases encode disk-format field widths. Changing them would alter structure sizes and make existing QNX filesystems unreadable.

## Test/Build Signals
Signals include compile tests for `qnx4_fs.h`, structure-size assertions where present, and mount/read tests for QNX4 images.
