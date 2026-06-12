# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cxgb4_cudbg.h

## Purpose

This header defines the cxgb4 CUDBG orchestration interface: dump flags, buffer sizing constants, entity callback table entries, and public functions used by ethtool and vmcore dump paths.

## Important APIs/data structures

- `CXGB4_ETH_DUMP_NONE`, `CXGB4_ETH_DUMP_MEM`, `CXGB4_ETH_DUMP_HW`, `CXGB4_ETH_DUMP_FLASH`, and `CXGB4_ETH_DUMP_ALL` define selectable dump categories.
- `CXGB4_ETH_DUMP_MAX` defines the maximum dump category mask.
- `CUDBG_DUMP_BUFF_SIZE` and `CUDBG_COMPRESS_BUFF_SIZE` define capped output and staging sizes used by compressed collection.
- `typedef int (*cudbg_collect_callback_t)(...)` standardizes collector callback signatures.
- `struct cxgb4_collect_entity` pairs a CUDBG entity ID with a collector callback.
- Public functions are `cxgb4_cudbg_collect()`, `cxgb4_get_dump_length()`, `cxgb4_init_ethtool_dump()`, and `cxgb4_cudbg_vmcore_add_dump()`.

## Control flow

The header has no executable control flow. Its flags drive the selection logic in `cxgb4_cudbg.c`, and its callback type ensures all collectors share the same invocation contract.

## Dependencies

It includes `cudbg_if.h`, `cudbg_lib_common.h`, `cudbg_entity.h`, and `cudbg_lib.h`, so users see CUDBG entity IDs, common headers, entity payload schemas, and collector prototypes. Function declarations require `struct adapter`.

## Integration points

Ethtool dump code and crash dump registration code include this header to call collection and length functions. `cxgb4_cudbg.c` uses `struct cxgb4_collect_entity` for its hardware, memory, and flash dispatch tables.

## Risks

- Dump flag values are part of the ethtool-facing behavior; changing them can break callers' expectations.
- Buffer caps influence whether large dumps are expected to be compressed; mismatched sizing can cause partial data.
- Adding a new entity requires updates both here indirectly through included collector declarations and in the orchestration tables.

## Test/build signals

Compilation of `cxgb4_cudbg.c` and ethtool integration validates this header. Runtime signals include ethtool accepting dump flags, length queries matching collection behavior, and vmcore dump registration using the same collection path.
