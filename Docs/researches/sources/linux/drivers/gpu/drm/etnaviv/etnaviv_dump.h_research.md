# Research: sources/linux/drivers/gpu/drm/etnaviv/etnaviv_dump.h

## Purpose
This header defines the Etnaviv devcoredump file format tags and structures plus the `etnaviv_core_dump` declaration.

## Important APIs/Data Structures
The enum defines `ETDUMP_MAGIC` and buffer object types `ETDUMP_BUF_REG`, `ETDUMP_BUF_MMU`, `ETDUMP_BUF_RING`, `ETDUMP_BUF_CMD`, `ETDUMP_BUF_BOMAP`, `ETDUMP_BUF_BO`, and `ETDUMP_BUF_END`. `struct etnaviv_dump_object_header` stores magic, type, file offset, file size, IOVA, and type-specific data. `struct etnaviv_dump_registers` stores a register/value pair. Under `__KERNEL__`, the header declares `etnaviv_core_dump`.

## Control Flow
There is no runtime control flow in the header. Dump creation code writes a contiguous table of object headers followed by data payloads and terminates with an `ETDUMP_BUF_END` header.

## Dependencies
The header depends on Linux fixed-width types and, for kernel builds, a forward declaration of `struct etnaviv_gem_submit`.

## Integration Points
`etnaviv_dump.c` uses this format to emit devcoredumps. Diagnostic consumers use the magic, type, offsets, sizes, and IOVA fields to parse register snapshots, MMU dumps, rings, command buffers, and BO contents.

## Risks
The format is binary and little-endian; changing fields or enum values can break tooling. `file_offset` and `file_size` are 32-bit, so extremely large dumps would be constrained by the format.

## Test/Build Signals
Build signals include successful inclusion from dump code. Runtime signals include dump headers with `ETDUMP_MAGIC`, well-ordered object records, and a final `ETDUMP_BUF_END` marker.
