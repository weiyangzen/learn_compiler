# Research: sources/linux/block/partitions/ldm.h

## Purpose
Defines the on-disk constants, parser limits, and in-memory structures used by the LDM dynamic-disk parser. It is the schema contract shared by `ldm.c`.

## Important APIs/Data Structures
- Magic constants: `MAGIC_VMDB`, `MAGIC_VBLK`, `MAGIC_PRIVHEAD`, `MAGIC_TOCBLOCK`.
- Type identifiers: `VBLK_VOL5`, `VBLK_CMP3`, `VBLK_PRT3`, `VBLK_DSK3`, `VBLK_DSK4`, `VBLK_DGR3`, `VBLK_DGR4`.
- Feature flags and static-size constants such as `VBLK_FLAG_*` and `VBLK_SIZE_*`.
- Layout constants: `LDM_DB_SIZE`, `OFF_PRIV*`, `OFF_TOCB*`, `OFF_VMDB`, `LDM_PARTITION`.
- In-memory parse objects: `struct privhead`, `struct tocblock`, `struct vmdb`, `struct vblk_*`, `struct vblk_head`, `struct vblk`, `struct frag`, `struct ldmdb`.

## Control Flow
This header does not execute control flow directly, but it shapes all of `ldm.c`’s branches. The parser uses the offset constants to find metadata copies, the type/flag constants to dispatch VBLK records, and the list-bearing structs to collect disk groups, disks, volumes, components, and partitions before creating Linux block partitions.

## Dependencies
- Kernel core types, UUID support, lists, filesystem types, and unaligned access helpers.
- Forward declaration of `struct parsed_partitions` for the scanner entrypoint context.

## Integration Points
- Included by `ldm.c` as the authoritative metadata description.
- Encodes assumptions about the Windows dynamic-disk format that must stay synchronized with parser logic.
- Exposes the distinction between raw VBLK parsing and higher-level `ldmdb` list organization.

## Risks
- Any drift between these offsets/flags and the actual on-disk format would break parsing in subtle ways.
- The static sizes (`VBLK_SIZE_*`) are hard parser invariants; changing them without coordinated decode logic would cause false corruption reports.
- The structures are parse-oriented rather than ABI-oriented, so consumers should treat them as internal implementation details.

## Test/Build Signals
- Compile-time signals include type availability and macro consistency only; there is no executable logic here.
- Functional validation happens indirectly through `ldm.c` tests that exercise each constant family and structure field.
