# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cxgb4_cudbg.c

## Purpose

This file orchestrates CUDBG dump collection for cxgb4. It selects entity groups for hardware, memory, and flash dumps, computes required dump length, builds top-level CUDBG headers, dispatches entity collectors, manages optional compression buffers, initializes ethtool dump metadata, and registers vmcore device dumps.

## Important APIs/data structures

- `cxgb4_collect_hw_dump`, `cxgb4_collect_mem_dump`, and `cxgb4_collect_flash_dump` are tables of `struct cxgb4_collect_entity` mapping CUDBG entity IDs to collector callbacks.
- `cxgb4_get_dump_length()` sums entity lengths for requested dump flags and caps large compressed dumps to `CUDBG_DUMP_BUFF_SIZE`.
- `cxgb4_cudbg_collect()` is the main collection entry point for ethtool/vmcore users.
- `cxgb4_init_ethtool_dump()` initializes `adapter->eth_dump`.
- `cxgb4_cudbg_vmcore_add_dump()` registers crash dump collection through `vmcore_add_device_dump()`.

## Control flow

Length calculation scans the requested entity tables and calls `cudbg_get_entity_length()`, adding serial flash size for flash dumps. If zlib workspace is available and the calculated length exceeds the CUDBG cap, it returns the capped size.

Collection initializes `struct cudbg_init`, `struct cudbg_buffer`, and `struct cudbg_hdr`, verifies that the provided buffer can hold the top-level header plus all entity headers, enables zlib compression when workspace allocation succeeds, and advances the data offset past the headers. It then dispatches requested entity tables through `cxgb4_cudbg_collect_entity()`. Each entity header records type, start offset, final size, collector status, and system warning/error fields. Failed entities reset the buffer offset to their start so later entities can use the space.

After collection, it frees compression state, writes total data length, and returns either the full caller-provided compressed size or the actual uncompressed total.

## Dependencies

The file depends on `t4_regs.h`, `cxgb4.h`, `cxgb4_cudbg.h`, and `cudbg_zlib.h`. It depends on all collector prototypes from `cudbg_lib.h` through `cxgb4_cudbg.h`, CUDBG header structures, adapter firmware/chip parameters, Linux vmcore device dump support, and vmalloc allocation.

## Integration points

Ethtool dump operations call `cxgb4_get_dump_length()` and `cxgb4_cudbg_collect()`. Crash dump support calls `cxgb4_cudbg_vmcore_add_dump()`, whose callback collects an all-entities dump into vmcoredd storage. The entity tables are the bridge between high-level dump flags and `cudbg_lib.c` collector implementations.

## Risks

- Entity table ordering and entity IDs must remain consistent with dump parsers and header indexing through `cudbg_get_entity_hdr()`.
- Compression allocation failure intentionally falls back to uncompressed collection, which can require more output space than a caller expected.
- `cudbg_free_compress_buff()` is called even when compression allocation was not active; `vfree(NULL)` is safe, but future changes should preserve that behavior.
- Failed collectors are logged per entity and collection continues, so callers must inspect entity headers for partial dumps.

## Test/build signals

Build coverage comes from `cxgb4_cudbg.o`. Runtime signals include correct ethtool dump length reporting for HW/MEM/FLASH flags, valid CUDBG headers, per-entity error accounting, compressed and uncompressed collection paths, vmcoredd registration, and successful dump parsing after individual collector failures.
