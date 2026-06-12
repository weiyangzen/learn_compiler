# Research: sources/linux/include/xen/interface/grant_table.h

## Purpose
This header defines Xen grant-table entries and hypercall operation payloads for sharing, mapping, copying, transferring, and managing page ownership between domains. It is the central ABI for foreign page access in paravirtual drivers.

## Important APIs/Data Structures
Core types are `grant_ref_t`, `grant_handle_t`, and `grant_status_t`. `struct grant_entry_v1`, `struct grant_entry_header`, and `union grant_entry_v2` describe grant-table formats. Entry flags include `GTF_permit_access`, `GTF_accept_transfer`, `GTF_transitive`, `GTF_readonly`, `GTF_reading`, `GTF_writing`, and transfer-completion flags. Hypercall structs include `gnttab_map_grant_ref`, `gnttab_unmap_grant_ref`, `gnttab_setup_table`, `gnttab_transfer`, `gnttab_copy`, `gnttab_query_size`, `gnttab_unmap_and_replace`, `gnttab_set_version`, `gnttab_get_status_frames`, `gnttab_get_version`, `gnttab_swap_grant_ref`, and `gnttab_cache_flush`. Status constants are `GNTST_*`.

## Control Flow
The comments specify ordering-sensitive grant entry lifecycles: initialize fields, issue a write barrier, then publish flags; invalidate only after checking Xen-owned reading/writing bits with atomic compare-exchange; wait for transfer completion after Xen commits a transfer. Operation structs model batched hypercall inputs and outputs, where Xen writes status and result fields.

## Dependencies
It includes `xen/interface/xen.h` for Xen primitive types and guest-handle macros. It also interacts with the feature bit `XENFEAT_gnttab_map_avail_bits` from the feature interface.

## Integration Points
Most Xen I/O protocols in this subset use grant references for rings and data buffers. Block, network, display, sound, 9pfs, pvcalls, TPM, and USB structures either embed `grant_ref_t` directly or rely on grant-backed shared pages.

## Risks
The ABI is highly concurrency-sensitive. Missing barriers, reusing active entries, mishandling version 1 versus 2 layout, or unmapping with a mismatched handle can create stale mappings, leaked access, data corruption, or undefined hypervisor behavior. Transfer failure semantics are subtle because ownership may be lost even on some errors.

## Test/Build Signals
Compile-time signals are correct struct packing and handle macro expansion. Runtime signals include successful map/unmap pairs, stable status codes, no active grants at version switching, and stress tests around concurrent invalidation, copy boundaries, and grant-table exhaustion.
