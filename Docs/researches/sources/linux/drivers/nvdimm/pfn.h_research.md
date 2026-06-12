# Research: sources/linux/drivers/nvdimm/pfn.h

## Purpose
`pfn.h` defines the on-media superblock format used by NVDIMM PFN and DAX namespace personalities.

## Important APIs/Data Structures
- `PFN_SIG` and `DAX_SIG` identify fsdax and devdax metadata blocks.
- `struct nd_pfn_sb` records the signature, UUIDs, flags, version, data offset, PFN count, mode, alignment, page-size metadata, padding, and checksum.
- Versioned fields include `start_pad`, `end_trunc`, `align`, `page_size`, and `page_struct_size`.

## Control Flow
The header has no runtime control flow. Its layout is consumed by `pfn_devs.c` and pmem/DAX setup code when validating or initializing namespace metadata.

## Dependencies
It depends on fixed-width Linux types and memory-zone/page constants. The format is endian-tagged for fields stored on persistent media.

## Integration Points
`pfn_devs.c` reads, validates, updates, and writes this structure at the NVDIMM info-block offset. `pmem.c` consumes validated offsets and padding to map fsdax devices.

## Risks
This is an on-media ABI: field size, order, padding, and checksum behavior must remain compatible. Legacy `start_pad` semantics are explicitly deprecated but still need read support for older block-I/O configurations.

## Test/Build Signals
Build-time checks are indirect through consumers. Runtime validation comes from namespace creation, re-probe of existing PFN/DAX metadata, checksum checks, and compatibility with older metadata minor versions.
