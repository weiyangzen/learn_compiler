# Research: sources/linux/fs/udf/ecma_167.h

## Purpose
`ecma_167.h` defines the ECMA-167 and UDF on-disk descriptor layouts and constants used by the UDF filesystem. It is the media-format contract for volume descriptors, partition maps, logical block addresses, allocation descriptors, file identifiers, file entries, extended attributes, space bitmaps, and extent type flags.

## Important APIs/Data Structures
- Descriptor primitives: `struct tag`, `charspec`, `timestamp`, `regid`, `extent_ad`, `kernel_extent_ad`, `lb_addr`, `kernel_lb_addr`, `short_ad`, `long_ad`, `kernel_long_ad`, `ext_ad`, and `kernel_ext_ad`.
- Volume structures: volume structure descriptors, primary/anchor/logical volume descriptors, partition descriptors, partition maps, unallocated-space descriptors, and logical volume integrity descriptors.
- File structures: `fileSetDesc`, `partitionHeaderDesc`, `fileIdentDesc`, `allocExtDesc`, `icbtag`, `fileEntry`, `extendedFileEntry`, `indirectEntry`, and `terminalEntry`.
- Extended attributes: `extendedAttrHeaderDesc`, generic and specific extended attribute structures, device specs, and implementation/application use attributes.
- Constants: descriptor tag IDs, character set IDs, partition access types, file characteristics, ICB file types and flags, file permission bits, extent type masks, and extent type values.

## Control Flow
This header has no runtime control flow. UDF code maps disk bytes into these packed structures, converts endian fields to CPU form, validates descriptor tags, interprets extent and allocation flags, and writes descriptors back through these layouts.

## Dependencies
The file depends on Linux type aliases such as `uint8_t`, `__le16`, `__le32`, and `__le64`, plus packed layout behavior. Users provide endian conversion and checksum helpers.

## Integration Points
- `balloc.c` uses `spaceBitmapDesc`, `unallocSpaceEntry`, `logicalVolIntegrityDesc`, extent type flags, and allocation descriptors.
- `directory.c` and `dir.c` use `fileIdentDesc`, FID flags, descriptor tags, and allocation descriptor structures.
- `file.c`, `ialloc.c`, and `inode.c` use file entries, extended file entries, ICB flags/file types, permissions, timestamps, device specs, and logical block addresses.
- Low-level mount and partition code outside this subset parse volume and partition descriptors from this header.

## Risks
- Layout and packing must match ECMA-167 exactly; field movement or type-size changes are media-format breaks.
- Endian fields must always be converted. Treating little-endian disk fields as CPU-native values can misinterpret sizes, block addresses, and flags.
- Several bitfields share one integer, especially extent length/type and ICB flags; incorrect masking can confuse allocation state with length.
- The header includes both disk and kernel-normalized address forms; mixing them without conversion risks wrong block mapping.

## Test/Build Signals
- Build signals include successful compilation of all UDF objects against these structure definitions.
- Runtime validation comes from mounting media with FE and EFE entries, short and long allocation descriptors, inline data, metadata partitions, space bitmaps, and varied file types.
- Fuzz/corruption tests should target descriptor tag IDs, CRC lengths, extent flags, and oversized allocation or extended-attribute lengths.
