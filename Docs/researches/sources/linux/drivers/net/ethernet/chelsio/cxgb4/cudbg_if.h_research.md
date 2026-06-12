# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cudbg_if.h

## Purpose

This header defines the public CUDBG interface constants, entity IDs, error codes, version numbers, and initialization context passed through cxgb4 dump collection.

## Important APIs/data structures

- CUDBG status codes include no-memory, entity-not-found, not-implemented, system error, missing core clock, and partial-data statuses.
- `CUDBG_MAJOR_VERSION` and `CUDBG_MINOR_VERSION` define the dump format version produced by this driver.
- `enum cudbg_dbg_entity_type` assigns stable numeric IDs for each dump entity, from register dump and devlog through memory, TCAM, queue descriptors, flash, and `CUDBG_MAX_ENTITY`.
- `struct cudbg_init` carries the active `struct adapter`, output buffer, output size, compression mode, compression buffer, compression buffer size, and zlib workspace.
- `cudbg_mbytes_to_bytes()` converts hardware memory size fields into bytes.

## Control flow

The header has no runtime control flow. `cxgb4_cudbg.c` uses the version and entity maximum to build the dump header, and `cudbg_lib.c` switches on entity IDs to calculate sizes and collect payloads.

## Dependencies

The file assumes `struct adapter` is visible to users and depends on kernel integer types. Error values and entity IDs are consumed by CUDBG collector, ethtool dump, and crash dump paths.

## Integration points

This is included by `cudbg_common.c`, `cudbg_lib.c`, `cudbg_zlib.c`, and `cxgb4_cudbg.c`. It forms the top-level interface between cxgb4 orchestration and individual entity collectors.

## Risks

- Entity ID renumbering would break compatibility with existing dump parsers.
- Version numbers must be updated deliberately when the dump format changes.
- `cudbg_mbytes_to_bytes()` multiplies an unsigned int by 1 MiB, so oversized memory fields could overflow a 32-bit return.

## Test/build signals

Successful CUDBG builds validate compile-time use. Runtime signals include generated dump headers with expected version/entity counts and collectors returning defined CUDBG status codes in entity headers.
