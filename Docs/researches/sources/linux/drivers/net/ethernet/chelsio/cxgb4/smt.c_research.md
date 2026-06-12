# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/smt.c

## Purpose
This file implements Source MAC Table management for cxgb4 switch filters. It allocates software SMT entries, reference-counts source MAC usage, writes entries to adapter firmware/hardware via CPL work requests, and processes SMT write replies.

## Important APIs/Data Structures
- `t4_init_smt()` allocates `struct smt_data`, initializes the fixed 256-entry table, per-entry spinlocks, the table rwlock, states, indices, MAC addresses, and reference counts.
- `cxgb4_smt_alloc_switching()` is the exported netdev-facing allocator for switch-filter source MAC entries.
- `cxgb4_smt_release()` decrements an entry reference count and returns the entry to `SMT_STATE_UNUSED` when the count reaches zero.
- `do_smt_write_rpl()` handles firmware CPL SMT write replies and marks entries `SMT_STATE_ERROR` on nonzero status.
- Internal helpers `find_or_alloc_smte()`, `t4_smte_free()`, `write_smt_entry()`, and `t4_smt_alloc_switching()` implement table lookup, reuse, and hardware programming.

## Control Flow
Initialization calls `t4_init_smt()`, which allocates a flexible array of `struct smt_entry` objects sized by `SMT_SIZE`. Allocation enters `cxgb4_smt_alloc_switching()`, obtains the adapter, takes the table write lock, searches for an existing switching entry with the same source MAC or records the first unused entry, then locks the chosen entry. A new entry gets refcount one, `SMT_STATE_SWITCHING`, PF/VF metadata, copied MAC bytes, and a hardware write through `write_smt_entry()`. A reused entry only increments `refcnt`.

`write_smt_entry()` builds either a T4/T5 `cpl_smt_write_req` that programs a two-entry row or a T6 `cpl_t6_smt_write_req` that programs one entry. It embeds the firmware event queue ID in the TID bits so replies can be routed back, sets row/index parameters, and sends the request over `t4_mgmt_tx()`. Release locks only the entry, decrements `refcnt`, and clears state if the entry has not already been recycled.

## Dependencies
- Local headers `cxgb4.h`, `smt.h`, `t4_msg.h`, `t4fw_api.h`, `t4_regs.h`, and `t4_values.h`.
- Linux allocation, locking, Ethernet address helpers, SKB allocation, and endian helpers through included driver/kernel headers.
- Firmware/CPL definitions for `CPL_SMT_WRITE_REQ`, `cpl_smt_write_req`, `cpl_t6_smt_write_req`, `cpl_smt_write_rpl`, `INIT_TP_WR`, `OPCODE_TID`, `SMTW_*`, and TID queue routing.
- Chip-version logic via `CHELSIO_CHIP_VERSION()` and `CHELSIO_T5`.

## Integration Points
- Switch filter code can call `cxgb4_smt_alloc_switching()` and `cxgb4_smt_release()` to bind source MAC rewrite state to filter lifetimes.
- Hardware programming uses `t4_mgmt_tx()` from `sge.c`, so SMT writes depend on control queue availability.
- Firmware replies are expected to reach the adapter event handling path and call `do_smt_write_rpl()`.
- The adapter stores the allocated table at `adap->smt`; callers must initialize it before allocation or reply handling.

## Risks
- `write_smt_entry()` allocation failures return `-ENOMEM`, but `t4_smt_alloc_switching()` does not roll back the software entry when the write fails. Callers may hold an entry that was not programmed.
- T4/T5 row programming copies the neighbor entry in the same row. If the neighbor's software MAC is stale or being modified incorrectly, the request can overwrite both hardware entries.
- Refcounting is protected per entry plus by the table write lock during allocation, but release only takes the entry lock; misuse by callers can still underflow `refcnt`.
- Reply handling marks an entry `SMT_STATE_ERROR` on failure but does not notify the original allocator directly.

## Test/Build Signals
- Build signals include successful resolution of CPL and firmware macros from the cxgb4 headers.
- Runtime errors are logged with `dev_err()` for unexpected SMT write reply status.
- Useful behavioral checks are repeated allocation of the same MAC to confirm refcount reuse, allocation until `SMT_SIZE` exhaustion, release-to-unused transitions, and T4/T5 versus T6 request formatting.
