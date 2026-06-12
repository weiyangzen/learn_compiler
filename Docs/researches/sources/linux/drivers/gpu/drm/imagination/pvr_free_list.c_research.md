# Research: sources/linux/drivers/gpu/drm/imagination/pvr_free_list.c

## Purpose
`pvr_free_list.c` implements PowerVR parameter-manager free-list creation, growth, destruction, and firmware recovery handling. It converts userspace free-list creation arguments into a protected GEM-backed stack of PM physical page numbers plus a firmware-visible `rogue_fwif_freelist` object.

## Important APIs/data structures
Key exported APIs are `pvr_get_free_list_min_pages()`, `pvr_free_list_create()`, `pvr_destroy_free_lists_for_file()`, `pvr_free_list_put()`, `pvr_free_list_add_hwrt()`, `pvr_free_list_remove_hwrt()`, `pvr_free_list_process_grow_req()`, and `pvr_free_list_process_reconstruct_req()`. The central data structures are `struct pvr_free_list`, `struct pvr_free_list_node`, GEM-backed page objects, and firmware command payloads `rogue_fwif_fwccb_cmd_freelist_gs_data` and `rogue_fwif_fwccb_cmd_freelists_reconstruction_data`.

## Control flow
Creation validates alignment, grow policy, and a VM mapping for the userspace-provided free-list buffer, allocates a firmware ID in `pvr_dev->free_list_ids`, creates the firmware structure, and grows the list to the initial page count. Growth allocates a protected GEM object, obtains its DMA scatterlist, writes PM page frame numbers into the free-list stack with `pvr_free_list_insert_pages_locked()`, tracks the allocation in `mem_block_list`, and reserves `ready_pages` for firmware-side OOM handling. Firmware grow requests add back consumed ready pages, attempt another host-side grow, and return a KCCB update. Reconstruction rebuilds the stack from all allocation nodes and resets attached HWRT state after firmware recovery.

## Dependencies
The file depends on `pvr_gem` for protected memory allocation, CPU mappings, and DMA scatterlists; `pvr_vm` for locating the free-list buffer in a VM context; `pvr_fw` and KCCB helpers for firmware object cleanup and responses; `pvr_hwrt` for the list of render targets using a free list; xarrays for handle and firmware-ID lookup; and Rogue FWIF definitions for firmware data layout.

## Integration points
Userspace reaches this through the create-free-list ioctl path, which later stores the returned object in the per-file free-list handle xarray. HWRT creation looks up free lists and adds HWRT nodes to the local free-list list. Firmware FWCCB processing calls the grow and reconstruction handlers, and release paths call `pvr_fw_structure_cleanup()` before destroying the firmware object.

## Risks
The code relies on strict lock discipline around `free_list->lock` because host-side page counts, ready pages, memory blocks, and attached HWRTs are mutated from normal creation/destruction paths and firmware-request paths. Free-list alignment and size validation are critical because firmware interprets entries as 32-bit PFNs at Rogue PM page granularity. Reconstruction maps each HWRT firmware object while holding the free-list mutex, so future changes should avoid introducing lock inversions with HWRT destruction. `pvr_free_list_process_grow_req()` mutates counters before reacquiring the lock in `pvr_free_list_grow()`, which makes the surrounding firmware serialization assumptions important.

## Test/build signals
Compile coverage should catch missing FWIF symbols, list/xarray usage errors, and `BUILD_BUG_ON()` assumptions about PM page size. Runtime signals include successful free-list ioctl creation, HWRT creation accepting only adequately sized local free lists, FW grow-update KCCB traffic under PM memory pressure, and reconstruction completion after HWR without leaked free-list IDs or busy firmware cleanup warnings.
