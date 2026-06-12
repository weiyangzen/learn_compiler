# Research: sources/linux/mm/kfence/kfence.h

## Purpose
`kfence.h` is the internal KFENCE header shared by the allocator core, report code, and tests. It defines canary patterns, object metadata, state and error enums, pool metadata sizing, address-to-metadata mapping, and internal report/debug APIs.

## Important APIs and Data Structures
- Canary definitions: `KFENCE_CANARY_PATTERN_U8(addr)` and `KFENCE_CANARY_PATTERN_U64`.
- Stack depth: `KFENCE_STACK_DEPTH`.
- Object state enum: `KFENCE_OBJECT_UNUSED`, `KFENCE_OBJECT_ALLOCATED`, `KFENCE_OBJECT_RCU_FREEING`, and `KFENCE_OBJECT_FREED`.
- Tracking structures: `struct kfence_track` and `struct kfence_metadata`.
- Metadata sizing/mapping: `KFENCE_METADATA_SIZE`, external `kfence_metadata`, and `addr_to_metadata()`.
- Error/fault enums: `enum kfence_error_type` and `enum kfence_fault`.
- Internal APIs: `kfence_report_error()`, `kfence_handle_fault()`, and `kfence_print_object()`.

## Control Flow
Runtime code uses `addr_to_metadata()` on slow paths to map a pool address to its metadata slot. The mapping first verifies the address belongs to the KFENCE pool, then computes the object index from the alternating guard/object page layout. Core allocation/free code updates `struct kfence_metadata`; report code consumes it to print object state and stacks; fault handling uses `enum kfence_error_type` and `enum kfence_fault` to separate classification from final action.

## Dependencies
The header depends on core MM types, slab internals from `../slab.h`, spinlocks, RCU, optional memcg object extensions, and public KFENCE declarations such as `__kfence_pool` and `is_kfence_address()`.

## Integration Points
- `core.c` owns metadata lifecycle, freelist membership, and state transitions.
- `report.c` reads metadata under `meta->lock` and formats reports.
- `kfence_test.c` uses the same enums and pool mapping to validate behavior.
- Slab and page fault code interact with KFENCE through public wrappers that ultimately use these internal definitions.

## Risks
- `addr_to_metadata()` relies on the pool layout of two pages per object plus the leading guard pages; layout changes must update the index formula.
- `struct kfence_metadata::cache` can become `NULL` after cache destruction, so report paths must tolerate destroyed caches.
- `unprotected_page` is guarded by `meta->lock`; fault and free paths must coordinate to avoid leaving pages accessible.
- Canary constants are tied to byte address low bits; changing them affects corruption detection and tests.

## Test/Build Signals
- Compile with `CONFIG_KFENCE_NUM_OBJECTS > 0`; the header has a static assertion in core code.
- Tests should validate address-to-metadata mapping for object pages, guard edges, and invalid pool offsets.
- Report tests should cover all `enum kfence_error_type` variants and all configured fault policies.
