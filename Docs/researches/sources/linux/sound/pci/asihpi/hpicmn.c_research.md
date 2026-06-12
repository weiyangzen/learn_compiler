# Research: sources/linux/sound/pci/asihpi/hpicmn.c

## Purpose

`hpicmn.c` provides shared HPI backend services: response-header validation, global adapter registry management, common subsystem message handling, control-cache allocation, control-cache lookup, cached response synthesis, and cache synchronization after successful set-state operations.

## Important APIs and Data Structures

- `struct hpi_adapters_list` owns the global adapter array, adapter-list spinlock, and adapter count.
- `hpi_validate_response()` checks that a DSP response has response type and matches the request object/function.
- `hpi_add_adapter()`, `hpi_delete_adapter()`, and `hpi_find_adapter()` maintain and query the shared adapter registry.
- `HPI_COMMON()` handles subsystem-level common requests such as driver load/unload, adapter count, and adapter enumeration.
- `struct hpi_control_cache` allocation/free is handled by `hpi_alloc_control_cache()` and `hpi_free_control_cache()`.
- `hpi_check_control_cache()` and `hpi_check_control_cache_single()` synthesize responses from cached control records.
- `hpi_cmn_control_cache_sync_to_msg()` and `_single()` update cached state after successful control set messages.
- `pad_desc` and `struct pad_ofs_size` describe string fields inside cached PAD controls.

## Control Flow

Adapter registry flow is lock-protected. Driver load wipes the adapter list and initializes its lock. Backend create paths call `hpi_add_adapter()`, which validates the requested index, relocates duplicates to a free slot when possible, stores the adapter object, initializes its DSP lock, and increments the count. Delete clears the slot and decrements the count. Lookup returns a slot only when the index is in range and the stored adapter has a nonzero type.

Control-cache flow is lazy. `hpi_alloc_control_cache()` records the raw DSP cache pointer and allocates a lookup array. The first lookup calls `control_cache_alloc_check()`, which walks variable-sized cache records, validates indexes and record sizes, populates `p_info[control_index]`, and marks the cache initialized with the number of cached controls. `hpi_check_control_cache()` then finds the requested control index, clears response error fields, and delegates to `hpi_check_control_cache_single()`, which switches on control type and requested attribute to fill HPI response fields. Set-state synchronization only runs when the DSP response succeeded.

`HPI_COMMON()` handles only request messages for the subsystem object. It initializes a subsystem response, wipes state on driver load, returns adapter enumeration/count, and rejects unknown functions.

## Dependencies

This file depends on `hpi_internal.h` for message/response layouts, adapter object declarations, cache record layouts, constants, and HPI error codes; `hpidebug.h` for logging; `hpimsginit.h` for response initialization; and `hpicmn.h` for public prototypes. It also uses OS lock helpers provided through `hpios.h` via `hpi_internal.h`.

## Integration Points

`hpi6000.c` and `hpi6205.c` both call the adapter registry functions after bootloading and during message dispatch. Both backends call `hpi_validate_response()` after DSP transactions. Control-cache helpers are shared by both backends, with `hpi6000.c` explicitly refreshing cache memory from DSP before lookup and `hpi6205.c` relying on DMA-updated cache memory plus memory barriers.

## Risks

The global adapter registry copies the whole `struct hpi_adapter_obj`, so backend create code must update or retrieve the registered copy when parent pointers or private state refer back to the adapter object. Duplicate index relocation changes `pao->index`, which backend and caller state must observe. Control-cache initialization trusts DSP-provided entry sizes and counts; bad sizes can leave cache uninitialized or partially populated. PAD string handling force-terminates cached fields and slices strings in 8-byte response chunks, so offsets and field-valid flags must be correct. Cache sync for `HPI_CONTROL_LEVEL` writes through `pC->u.vol` fields even though the control type is level, making union layout assumptions important.

## Test and Build Signals

Build signals include no prototype drift with `hpicmn.h` and valid packed-cache structure access from `hpi_internal.h`. Runtime signals include adapter count/enumeration matching create/delete operations, duplicate adapter indices relocating predictably or returning duplicate errors, `hpi_validate_response()` catching mismatched response headers, cache hits returning expected volume/meter/mux/sample-clock/PAD fields, and uncached attributes falling through to hardware paths.
