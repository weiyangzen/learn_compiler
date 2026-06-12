# Research: sources/linux/scripts/dtc/libfdt/fdt.h

## Purpose
`fdt.h` defines the on-wire flattened device tree layout: header fields, reserve-map entries, structure-block node/property records, tag constants, magic number, and version-specific header sizes.

## Important APIs/Data Structures
- `struct fdt_header` is the blob header with offsets, total size, format version, compatible version, boot CPU, and optional block sizes.
- `struct fdt_reserve_entry` stores a reserved memory range as big-endian 64-bit address and size.
- `struct fdt_node_header` begins an `FDT_BEGIN_NODE` record.
- `struct fdt_property` begins an `FDT_PROP` record and points into the strings block through `nameoff`.
- Constants include `FDT_MAGIC`, `FDT_BEGIN_NODE`, `FDT_END_NODE`, `FDT_PROP`, `FDT_NOP`, `FDT_END`, and `FDT_V*_SIZE`.

## Control Flow
This header has no executable control flow. Its definitions are consumed by parsers and writers that step through the blob by reading tags and offsets in the structure block.

## Dependencies
- Requires fixed-endian typedefs `fdt32_t` and `fdt64_t`, normally supplied by `libfdt_env.h` before inclusion through `libfdt.h`.
- Has an `__ASSEMBLER__` guard so constants can be used from assembler without C structure declarations.

## Integration Points
- Used by both dtc host-side serialization and libfdt runtime manipulation.
- Provides the ABI-like binary contract shared by bootloaders, kernels, firmware, and userspace tools that process DTBs.
- Version-size constants are used by `flattree.c` and `fdt.c` to write and validate old and current format headers.

## Risks
- Structure layout and tag numeric values are binary format contracts; changing them breaks every DTB consumer.
- All multi-byte fields are FDT-endian, not native-endian, so direct arithmetic on stored fields is incorrect.
- Flexible arrays in node/property records require callers to compute aligned lengths carefully.

## Test/Build Signals
- Build signal: C and assembler consumers include this header without needing unrelated libfdt internals.
- Compatibility signal: blobs written with these constants are accepted by existing libfdt and kernel boot paths.
- Regression signal: `sizeof(struct fdt_header)` remains compatible with `FDT_V17_SIZE` expectations when compiled as C.
