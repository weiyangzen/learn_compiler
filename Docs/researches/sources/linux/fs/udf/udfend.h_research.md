# Research: sources/linux/fs/udf/udfend.h

## Purpose
`udfend.h` provides endian conversion helpers between little-endian on-disk UDF address/extent structures and CPU-native kernel structures.

## Important APIs/Data Structures
- `lelb_to_cpu()` and `cpu_to_lelb()` convert logical block addresses.
- `lesa_to_cpu()` and `cpu_to_lesa()` convert short allocation descriptors.
- `lela_to_cpu()` and `cpu_to_lela()` convert long allocation descriptors.
- `leea_to_cpu()` converts extent descriptors.

## Control Flow
All functions are simple static inline field-by-field conversions. There is no allocation, I/O, or branching beyond the function calls.

## Dependencies
It depends on Linux/architecture byteorder helpers and UDF descriptor structs from included UDF headers.

## Integration Points
`namei.c` converts FID ICB locations, `super.c` converts fileset and integrity extents, `partition.c` and inode helpers use logical block addresses, and descriptor write paths use CPU-to-little-endian conversions before storing UDF addresses.

## Risks
These helpers are small but critical. Swapping the wrong field, missing a field, or using the wrong conversion direction would misaddress filesystem data. `cpu_to_lesa()` keeps the same `struct short_ad` type for input and output, so callers must pass CPU-native field values despite the on-disk-looking type.

## Test/Build Signals
Build signals are inline use across UDF. Runtime validation comes from mounting images with nontrivial partition references and extents, plus writing directory entries and allocation descriptors on architectures with different host endianness.

