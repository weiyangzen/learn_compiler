# Research: sources/linux/drivers/gpu/drm/amd/display/modules/vmid/vmid.c

## Purpose

This file implements the Display Core VMID helper module that maps page table base addresses to display VMID slots. It lets display code reuse an existing VMID for a known virtual address space, allocate a free VMID for a new page table base, and reprogram DC virtual memory context state when needed.

## Important APIs/Data Structures

- `struct core_vmid` wraps the public `struct mod_vmid`, a `struct dc *`, VMID capacity counters, the `ptb_assigned_to_vmid[MAX_VMID]` lookup table, and a baseline `struct dc_virtual_addr_space_config`.
- `MOD_VMID_TO_CORE()` converts the public module pointer back to the private implementation with `container_of`.
- `mod_vmid_create()`, `mod_vmid_destroy()`, `mod_vmid_reset()`, and `mod_vmid_get_for_ptb()` are the public lifecycle and lookup APIs.
- `add_ptb_to_table()`, `clear_entry_from_vmid_table()`, `get_existing_vmid_for_ptb()`, `get_next_available_vmid()`, and `evict_vmids()` are private table-management helpers.

## Control Flow

- Creation rejects `num_vmid <= 1` and `dc == NULL`, allocates `core_vmid`, stores the DC pointer, copies the base VA config, marks all PTB entries empty, and reserves VMID 0 by setting available slots to `num_vmid - 1`.
- `mod_vmid_get_for_ptb()` returns VMID 0 immediately for physical addressing (`ptb == 0`).
- For nonzero PTBs, lookup first scans the table for an existing assignment. On a miss, it copies `base_config`, fills `page_table_base_addr`, evicts inactive slots if none are marked available, chooses the next empty VMID from index 1 upward, records the PTB, and calls `dc_setup_vm_context()`.
- `evict_vmids()` asks DC for the active VMID bit vector with `dc_get_vmid_use_vector()`, then clears cached entries for VMIDs whose bit is not set.
- Reset clears all PTB assignments and restores the available count without reprogramming hardware directly.

## Dependencies

- Includes `mod_vmid.h`, which supplies the public module type, `MAX_VMID`, `struct dc`, `struct dc_virtual_addr_space_config`, allocation helpers, assertion macros, and DC VM context functions.
- Relies on DC callbacks `dc_get_vmid_use_vector()` and `dc_setup_vm_context()` for hardware-visible state.
- Uses kernel/driver allocation and memory helpers such as `kzalloc_obj`, `kfree`, and `memset`.

## Integration Points

- Display paths that need GPU virtual memory for scanout or display-side accesses call `mod_vmid_get_for_ptb()` before programming state that references a page table base.
- VMID 0 is an integration contract for physical-address operation and is never allocated to a nonzero PTB.
- The module assumes DC's use-vector is authoritative when reclaiming table entries, so synchronization with DC VMID lifetime is implicit through `dc_get_vmid_use_vector()`.

## Risks

- `num_vmid` is stored independently from `MAX_VMID`; loops run to `num_vmid`, while table writes are guarded by `MAX_VMID`. A caller passing a value larger than `MAX_VMID` could make read-side scans exceed the fixed array.
- The available counter is adjusted by table helpers but has no duplicate-clear protection, so misuse outside the intended flow could underflow or overcount.
- Eviction depends on a 16-bit VMID use vector and asserts the DC return value is `0..0xFFFF`; platforms with wider VMID sets would need a wider representation.
- There is no explicit locking in this file. Concurrent callers would need external serialization around lookup, eviction, and reset.

## Test/Build Signals

- Build signal: this file must compile with the Display Core module interfaces from `mod_vmid.h` and resolve `dc_setup_vm_context()`/`dc_get_vmid_use_vector()`.
- Unit-level signal: repeated calls with the same nonzero PTB should return the same VMID until reset or eviction.
- Behavioral signal: when all nonzero VMIDs are occupied, inactive VMIDs reported clear in the DC use vector should be made available and reprogrammed for the new PTB.
- Failure signal: invalid creation inputs return `NULL`; failed allocation also returns `NULL`, while inability to find a VMID after eviction triggers `ASSERT(0)`.
