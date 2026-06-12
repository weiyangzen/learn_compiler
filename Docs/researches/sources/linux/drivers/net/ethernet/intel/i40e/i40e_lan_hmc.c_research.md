# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_lan_hmc.c

## Purpose

`i40e_lan_hmc.c` implements LAN-specific HMC setup, teardown, object address resolution, and Tx/Rx queue context packing. It turns requested Tx/Rx/FCoE object counts into an aligned function-private-memory layout, allocates backing storage through the generic HMC layer, programs hardware HMC base/count registers, and writes software queue context structures into the bit-packed hardware context format.

## Important APIs/Data Structures

- `i40e_init_lan_hmc()` initializes `hw->hmc`, allocates the `hmc_obj` array, reads hardware maximums/object-size exponents, validates requested Tx/Rx/FCoE counts, computes aligned bases, and allocates the SD table.
- `i40e_configure_lan_hmc()` creates the full LAN HMC object in direct or paged mode and programs `I40E_GLHMC_*BASE` and `I40E_GLHMC_*CNT` registers for Tx, Rx, FCoE DDP, and FCoE filter objects.
- `i40e_shutdown_lan_hmc()` deletes the full LAN object and frees SD/object bookkeeping memory.
- `i40e_hmc_get_object_va()` resolves an object index to a CPU virtual address, handling direct and paged SD entries.
- `i40e_clear_lan_tx_queue_context()`, `i40e_set_lan_tx_queue_context()`, `i40e_clear_lan_rx_queue_context()`, and `i40e_set_lan_rx_queue_context()` expose queue-context operations.
- `struct i40e_context_ele` describes how one source structure field maps into a packed HMC bit field: source offset, source size, bit width, and destination LSB.
- `i40e_hmc_txq_ce_info[]` and `i40e_hmc_rxq_ce_info[]` are the authoritative Tx/Rx context packing tables.

## Control Flow

Initialization and configuration:

1. `i40e_init_lan_hmc()` sets the HMC signature and function id, allocates object metadata, and constructs the LAN memory layout in Tx, Rx, FCoE context, FCoE filter order.
2. It aligns each resource base to 512 bytes and computes total FPM size.
3. It derives the number of SD entries from total FPM size rounded by the 2 MiB direct backing-page size.
4. `i40e_configure_lan_hmc()` tries direct mode for direct-preferred/direct-only. If direct-preferred allocation fails, it falls back to paged mode.
5. `i40e_create_lan_hmc_object()` validates object ranges, computes SD/PD limits, allocates SD entries, optionally allocates PD backing pages, then publishes SD entries to hardware.
6. After backing storage exists, `i40e_configure_lan_hmc()` writes object base/count registers.

Teardown:

1. `i40e_shutdown_lan_hmc()` asks `i40e_delete_lan_hmc_object()` to remove the full LAN object.
2. Deletion removes valid PD backing pages first, then direct SD backing pages or PD pages.
3. Bookkeeping virtual memory is freed and pointers/counts are cleared.

Context programming:

1. Queue context set/clear resolves the target object address with `i40e_hmc_get_object_va()`.
2. Clear zeroes the whole context object.
3. Set iterates the context-element table and writes byte/word/dword/qword fields into little-endian packed HMC bytes.

## Dependencies

- Includes `i40e_alloc.h`, `i40e_debug.h`, `i40e_lan_hmc.h`, and `i40e_type.h`.
- Uses generic HMC helpers from `i40e_hmc.c`.
- Uses register access macros from `i40e_io.h` through the HMC headers.
- Depends on hardware register definitions for `I40E_GLHMC_*`, `I40E_PFHMC_*`, and context object-size registers.
- Uses Linux helpers such as `BIT`, `BIT_ULL`, `max`, `min`, `offsetof`, `sizeof_field`, and endian conversion helpers.

## Integration Points

- Driver probe/configuration code calls `i40e_init_lan_hmc()` and `i40e_configure_lan_hmc()` before queue contexts are programmed.
- Queue setup code passes populated `i40e_hmc_obj_txq` and `i40e_hmc_obj_rxq` structures to the context set functions.
- Generic HMC removal helpers handle DMA free and hardware SD/PD invalidation.
- Hardware queue engines consume the packed contexts stored in HMC backing memory.

## Risks

- Direct mode requires a contiguous DMA allocation for the full LAN object size; fallback to paged mode is only available for direct-preferred.
- Context packing is sensitive to bit widths, LSBs, source field sizes, and endian handling. A mismatch can silently program unusable queue contexts.
- `i40e_hmc_get_object_va()` assumes the SD/PD entries it indexes are valid; callers must ensure HMC configuration has completed and queue indices are in range.
- Error unwinding in object creation must remove partially allocated PDs/SDs in exact reverse order to avoid leaks or stale hardware mappings.
- The FPM base/count programming assumes bases fit the documented masks after division by 512.
- Deletion skips non-paged entries in the PD-removal loop and then removes SDs; inconsistent entry types or refcounts can leave resources busy or partially torn down.

## Test/Build Signals

- Build signals catch context table references and register macro availability.
- Probe and queue bring-up are core runtime tests: failures usually appear as HMC allocation errors, queue start failures, or missing traffic.
- Exercise both direct-preferred success and paged fallback paths where possible.
- Fault injection around DMA/virtual allocation should validate unwind behavior.
- Teardown/reload tests should check for leaks, stale SD entries, and successful reinitialization.
- Packet Tx/Rx tests after queue context programming validate packed context correctness.
