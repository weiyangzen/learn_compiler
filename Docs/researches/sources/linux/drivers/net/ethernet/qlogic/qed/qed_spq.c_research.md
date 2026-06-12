# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_spq.c

## Purpose

`qed_spq.c` implements the slow-path queue, event queue, and consolidation queue mechanics declared in `qed_sp.h`. It owns SPQ allocation, entry pooling, posting, doorbells, blocking waits, out-of-order completion tracking, event queue dispatch, and async completion callback registration.

## Important APIs and Data Structures

- SPQ blocking helpers `qed_spq_blocking_cb()`, `__qed_spq_block()`, and `qed_spq_block()` implement EBLOCK/BLOCK completion waits with a short busy delay, a longer sleep loop, MCP drain retry, and hardware error notification on stuck ramrods.
- `qed_spq_fill_entry()` validates completion mode and installs the internal blocking callback for BLOCK/EBLOCK entries.
- `qed_spq_hw_initialize()` prepares core context state for the SPQ CID, and `qed_spq_hw_post()` copies an entry into the producer chain and rings the doorbell.
- Async completion APIs are `qed_spq_register_async_cb()` and `qed_spq_unregister_async_cb()`, backed by `p_spq->async_comp_cb`.
- EQ functions include `qed_eq_alloc()`, `qed_eq_setup()`, `qed_eq_free()`, `qed_eq_prod_update()`, and `qed_eq_completion()`.
- SPQ functions include `qed_spq_alloc()`, `qed_spq_setup()`, `qed_spq_free()`, `qed_spq_get_entry()`, `qed_spq_return_entry()`, `qed_spq_post()`, `qed_spq_completion()`, and `qed_spq_pend_post()`.
- ConsQ functions are `qed_consq_alloc()`, `qed_consq_setup()`, and `qed_consq_free()`.
- The SPQ uses four lists: `free_pool`, `pending`, `completion_pending`, and `unlimited_pending`, plus a completion bitmap to advance the ring consumer only through consecutive completed echoes.

## Control Flow

Allocation creates the SPQ chain and DMA-coherent array of `struct qed_spq_entry`; setup initializes entry data pointers, list heads, statistics, CID context, chain state, and doorbell recovery registration. Posting fills the entry, adds it to the pending queue with normal or high priority, moves pending entries to completion-pending while ring space is available, and rings the SPQ doorbell. EBLOCK callers then wait for completion and return the entry to the pool themselves. EQ completion consumes firmware event-ring entries, dispatches async events to registered protocol callbacks, dispatches normal events to `qed_spq_completion()`, recycles EQ entries, updates the EQ producer, and attempts to post any pending SPQ work.

## Dependencies

The file depends on Linux IO, delay, DMA mapping, PCI, lists, spinlocks, and allocation primitives. Local dependencies include context management (`qed_cxt_*`), hardware/register access (`qed_hw.h`, `qed_reg_addr.h`), interrupt callbacks (`qed_int_register_cb()`), MCP drain and error notification, doorbell recovery, chain helpers, HSI definitions, SR-IOV `IS_VF()`, and protocol IDs. It calls lower-level macros such as `DOORBELL`, `REG_WR16`, `GET_GTT_REG_ADDR`, and `DMA_*`.

## Integration Points

`qed_sp_commands.c` and other command builders rely on `qed_spq_get_entry()` and `qed_spq_post()` for firmware ramrods. `qed_sriov.c` registers `qed_sriov_eqe_event()` as an async callback under `PROTOCOLID_COMMON`. Ethernet slow-path CQEs enter through `qed_eth_cqe_completion()`, which completes SPQ entries by echo. The EQ is registered on the slow-path status block via `qed_int_register_cb()`. Doorbell recovery is integrated through `qed_db_recovery_add()` and `qed_db_recovery_del()`.

## Risks

Concurrency and ownership are the main risks. The SPQ lock protects list movement, but callbacks run after releasing the lock and can post new ramrods. EBLOCK overflow entries use a temporary allocation copied into a real ring entry, requiring careful `post_ent` cleanup. The completion bitmap must handle out-of-order completions without freeing ring elements too early. Timeout handling escalates to MCP drain and hardware error notification, so false stuck-detection can trigger recovery paths. Recovery-in-progress short-circuits posts and synthesizes RDMA success return codes for some protocols.

## Test and Build Signals

Build coverage comes from compiling the driver with SPQ, EQ, interrupt, context, MCP, RDMA, and SR-IOV dependencies enabled. Runtime signals include successful PF/VF ramrod completions, correct async callback dispatch, EQ consumer/producers advancing, no "Failed to find an entry" messages for echoes, no stuck ramrod reports, successful doorbell recovery registration, and correct behavior when ring entries complete out of order.
