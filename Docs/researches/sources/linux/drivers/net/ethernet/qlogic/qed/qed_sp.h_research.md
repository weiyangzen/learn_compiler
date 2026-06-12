# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_sp.h

## Purpose

`qed_sp.h` is the local slow-path interface contract for the QLogic/Marvell `qed` driver. It defines the slow-path queue (SPQ), event queue (EQ), consolidation queue, ramrod payload union, completion modes, and exported helper prototypes used by command builders and completion handlers. The header does not implement behavior; it provides the shared vocabulary that `qed_spq.c`, `qed_sp_commands.c`, SR-IOV code, and protocol-specific slow-path code use to post firmware commands and consume firmware completions.

## Important APIs and Data Structures

- `enum spq_mode` distinguishes blocking completion through a caller-provided address (`QED_SPQ_MODE_BLOCK`), callback completion (`QED_SPQ_MODE_CB`), and internal blocking completion (`QED_SPQ_MODE_EBLOCK`).
- `struct qed_spq_comp_cb` describes asynchronous completion callbacks with `p_hwfn`, caller cookie, event-ring data, and firmware return code.
- `union ramrod_data` is the central payload overlay for all slow-path firmware commands declared in this header, including PF start/update/stop, queue start/stop/update, vport operations, RDMA, FCoE, iSCSI, NVMe/TCP, and VF start/stop ramrods.
- `struct qed_spq_entry` wraps one slow-path element header, its ramrod payload, priority, queue linkage, completion mode, callback state, EBLOCK completion state, and an alternate posted-entry pointer for unlimited pending EBLOCK entries.
- `struct qed_eq`, `struct qed_consq`, and `struct qed_spq` define the rings and in-memory state for event consumption, consolidation, slow-path posting, completion tracking, entry pools, and async protocol callbacks.
- `struct qed_sp_init_data` is the shared initializer input for ramrod command builders: CID, opaque FID, completion mode, and optional completion callback data.
- Exported APIs include SPQ lifecycle and posting (`qed_spq_alloc`, `qed_spq_setup`, `qed_spq_post`, `qed_spq_get_entry`, `qed_spq_return_entry`, `qed_spq_pend_post`), EQ lifecycle/completion (`qed_eq_alloc`, `qed_eq_setup`, `qed_eq_completion`, `qed_eq_prod_update`), ConsQ lifecycle, async callback registration, and common PF ramrods (`qed_sp_pf_start`, `qed_sp_pf_update`, `qed_sp_pf_update_tunn_cfg`, `qed_sp_pf_stop`, `qed_sp_heartbeat_ramrod`).

## Control Flow

The intended flow is: command code calls `qed_sp_init_request()` with `struct qed_sp_init_data`, fills the selected member of `union ramrod_data`, then posts the entry via `qed_spq_post()`. Completion arrives either through the event queue (`qed_eq_completion()` to `qed_spq_completion()`), through an Ethernet slow-path CQE (`qed_eth_cqe_completion()`), or through a registered async callback for protocol events. The header also encodes that EBLOCK entries are cleaned up differently from callback entries, because `struct qed_spq_entry` stores internal `comp_done` state and possibly `post_ent` if an overflow entry was copied into a real SPQ slot.

## Dependencies

The header depends on Linux list, slab, spinlock, kernel type headers, `linux/qed/qed_chain.h`, and local `qed.h` and `qed_hsi.h`. The HSI dependency is substantial: most fields in `union ramrod_data` are firmware ABI structures. Runtime users are expected to provide `struct qed_hwfn`, `struct qed_ptt`, event-ring data, slow-path CQE structures, and protocol IDs from the broader driver.

## Integration Points

`qed_spq.c` implements the queue structures and completion functions declared here. `qed_sp_commands.c` implements the common PF command builders and request initializer. `qed_sriov.c` uses `qed_sp_init_request()`, `qed_spq_post()`, and SPQ completion modes for VF start/stop ramrods and other VF-side configuration through protocol helpers. The async callback array in `struct qed_spq` is the hook used by SR-IOV common events and other protocols to receive event-ring notifications.

## Risks

Because `union ramrod_data` overlays many firmware payloads, size/alignment drift in HSI structs can affect all SPQ entries. Completion ownership is subtle: EBLOCK callers retain entries until the wait is over, while callback/blocking modes may be returned by completion code. `SPQ_RING_SIZE` is derived from firmware page size and `struct slow_path_element`; bitmap completion logic relies on echoes mapping into that ring size. Any new command must set the right CID, opaque FID, protocol, command ID, and completion mode or completions may be lost or misrouted.

## Test and Build Signals

This header has no standalone tests. Build coverage comes from compiling driver objects that include it, especially `qed_spq.c`, `qed_sp_commands.c`, protocol slow-path files, and `qed_sriov.c`. Useful runtime signals are successful PF start/stop, no SPQ timeout notices, event queue completions matching SPQ echoes, and successful callback registration for common SR-IOV events.
