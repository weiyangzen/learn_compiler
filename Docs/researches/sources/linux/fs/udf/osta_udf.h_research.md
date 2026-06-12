# Research: sources/linux/fs/udf/osta_udf.h

## Purpose
`osta_udf.h` defines OSTA UDF identifiers, revision suffixes, partition-map layouts, sparing/metadata/VAT structures, implementation-use attributes, and OS identifier constants used across the UDF driver.

## Important APIs/Data Structures
- Identifier strings such as `UDF_ID_COMPLIANT`, `UDF_ID_VIRTUAL`, `UDF_ID_SPARABLE`, `UDF_ID_METADATA`, and `UDF_ID_SPARING` drive domain and partition-map recognition.
- `struct domainIdentSuffix`, `struct UDFIdentSuffix`, `struct impIdentSuffix`, and `struct appIdentSuffix` define packed suffix formats for `regid` identifiers.
- `struct logicalVolIntegrityDescImpUse` stores UDF file/dir counters and read/write revision bounds.
- `struct virtualPartitionMap`, `struct sparablePartitionMap`, and `struct metadataPartitionMap` describe type-2 partition maps parsed by `super.c`.
- `struct virtualAllocationTable20`, `struct sparingTable`, `struct sparingEntry`, and `struct allocDescImpUse` define structures used by VAT, sparing, and FID implementation-use fields.

## Control Flow
This header has no runtime control flow. Its constants and packed structs are interpreted by UDF mount, partition translation, namespace, and LVID code.

## Dependencies
The file includes `ecma_167.h` for base ECMA structures and uses Linux fixed-width endian types. It is included through `udfdecl.h`, so most UDF source files see these definitions indirectly.

## Integration Points
`super.c` compares `regid.ident` strings against the partition and domain constants while loading logical volume descriptors and validating domain identifiers. `partition.c` reads `sparingTable` and `sparingEntry` for bad-block relocation. `namei.c` stores UDF unique IDs through `allocDescImpUse`. `udf_sb.h` keeps in-memory metadata that mirrors the metadata partition-map fields.

## Risks
All structures are `__packed` and represent on-disk ABI. Any layout change or endian-type misuse would corrupt descriptor parsing. String constants are used with prefix comparisons in some places, so identifier length and termination assumptions matter. Revision and write-protection flags influence whether mounts become read-only.

## Test/Build Signals
Build signals are compile-time layout and type checks from consumers. Runtime coverage comes from mounting images with type-1, virtual, sparable, and metadata partition maps, plus images with LVID implementation-use counters and domain write-protection flags.

