# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cudbg_lib_common.h

## Purpose

This header defines the common CUDBG dump container format and buffer/error structures shared by collection, compression, and orchestration code.

## Important APIs/data structures

- `CUDBG_SIGNATURE` identifies the top-level dump header.
- `enum cudbg_dump_type` currently defines mini dumps.
- `enum cudbg_compression_type` defines no compression and zlib compression.
- `struct cudbg_hdr` is the top-level dump header, including signature, versions, data length, entity count, chip version, dump type, and compression type.
- `struct cudbg_entity_hdr` records per-entity type, offset, size, status flags, warnings/errors, padding, and optional extension metadata pointer.
- `struct cudbg_ver_hdr` versions selected entity payloads.
- `struct cudbg_buffer` and `struct cudbg_error` are the common data and error carriers.
- `CDUMP_MAX_COMP_BUF_SIZE` and `CUDBG_CHUNK_SIZE` control compression chunking.

## Control flow

The header has no executable flow. `cxgb4_cudbg.c` creates a `cudbg_hdr` followed by an array of `cudbg_entity_hdr`; `cudbg_lib.c` fills entity buffers and aligns/pads each entity; `cudbg_common.c` and `cudbg_zlib.c` use `cudbg_buffer` to manage offsets.

## Dependencies

It depends on `struct cudbg_init` from `cudbg_if.h` for function prototypes. It uses kernel integer types and CUDBG compression constants consumed by multiple compilation units.

## Integration points

This is included by every CUDBG implementation file in this subset. Dump consumers use these layouts to locate and interpret each entity payload.

## Risks

- `struct cudbg_hdr` and `struct cudbg_entity_hdr` are dump ABI structures; incompatible layout changes can break tools.
- `CUDBG_CHUNK_SIZE` is derived from a maximum compressed buffer size rounded to KiB, so compression buffer sizing must stay aligned with this constant.
- `num_pad` and alignment behavior must match entity size accounting or downstream parsers may read wrong offsets.

## Test/build signals

Build validation comes through all CUDBG objects. Runtime signals include dumps with valid signature, entity offsets, 4-byte alignment, correct compression type, and parseable per-entity headers even when individual collectors fail.
