# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_ll2.h

## Purpose

This header defines the internal LL2 connection model used by the QED core driver. It declares the descriptor, queue, and connection structures shared with `qed_ll2.c`, sets the LL2 connection handle layout, and publishes the internal LL2 lifecycle and packet submission APIs used by other QED source files.

## Important APIs/Data Structures

- `QED_MAX_NUM_OF_LL2_CONNECTIONS` caps the total LL2 connections at four.
- `QED_MAX_NUM_OF_LL2_CONNS_PF`, `QED_MAX_NUM_OF_LEGACY_LL2_CONNS_PF`, `QED_MAX_NUM_OF_CTX_LL2_CONNS_PF`, `QED_LL2_LEGACY_CONN_BASE_PF`, and `QED_LL2_CTX_CONN_BASE_PF` split LL2 handles between legacy RAM-based queues and context-based queues.
- `struct qed_ll2_rx_packet` records one posted Rx buffer, including its list node, Rx BD pointer, DMA address, buffer length, cookie, parse metadata, VLAN, packet length, and opaque completion data.
- `struct qed_ll2_tx_packet` records one Tx packet, its BD count, firmware notification flag, caller cookie, and a flexible `bds_set[]` array sized by `tx_max_bds_per_packet`.
- `struct qed_ll2_rx_queue` owns Rx chain state, completion chain state, interrupt callback registration, firmware consumer pointer, descriptor lists, descriptor storage, producer update address, and context-based producer doorbell data.
- `struct qed_ll2_tx_queue` owns Tx chain state, callback registration, firmware consumer pointer, descriptor lists, doorbell data, producer/completion indices, current packet construction state, descriptor memory, and current completion snapshot.
- `struct qed_ll2_info` ties one LL2 connection together: mutex-protected activity state, acquire inputs, CID, handle/queue/stat IDs, Tx destination, callback table, and Rx/Tx queues.
- The declared API covers acquire, establish, Rx post, Tx prepare, Tx fragment fill, terminate, release, stats, allocation, setup, and free.

## Control Flow

- A hwfn first allocates an array of `struct qed_ll2_info` with `qed_ll2_alloc()` and initializes connection mutexes through `qed_ll2_setup()`.
- A client calls `qed_ll2_acquire_connection()` with `struct qed_ll2_acquire_data`; the implementation uses the handle split declared here to choose either the legacy or context-based connection range.
- After acquisition, `qed_ll2_establish_connection()` starts hardware queues and prepares the runtime fields in `struct qed_ll2_rx_queue` and `struct qed_ll2_tx_queue`.
- Rx callers repeatedly submit DMA buffers with `qed_ll2_post_rx_buffer()`, which fills `struct qed_ll2_rx_packet` entries and the underlying Rx chain.
- Tx callers submit the first fragment through `qed_ll2_prepare_tx_packet()` and any remaining fragments through `qed_ll2_set_fragment_of_tx_packet()`, which populates the flexible BD set in `struct qed_ll2_tx_packet`.
- Shutdown is staged through `qed_ll2_terminate_connection()` for firmware queue stop/flush and `qed_ll2_release_connection()` for software resource release.
- Device teardown finally calls `qed_ll2_free()` to release the per-hwfn LL2 connection array.

## Dependencies

- Kernel dependencies include basic types, list handling, mutexes, spinlocks, slab allocation, and `struct qed_chain` from `<linux/qed/qed_chain.h>`.
- Public LL2 contracts come from `<linux/qed/qed_ll2_if.h>`, including acquire data, callbacks, packet info, stats, and user-facing LL2 operation structures.
- Driver-private dependencies are `qed.h`, `qed_hsi.h`, and `qed_sp.h`, which provide hwfn/device structures, firmware descriptor types such as `core_rx_bd_with_buff_len` and `core_tx_bd`, and slowpath context definitions.

## Integration Points

- `qed_ll2.c` is the direct implementation consumer of every structure and function declared here.
- `qed_main.c` includes this header to allocate/deallocate the high-level LL2 interface during slowpath lifecycle and to expose LL2 ops when the active personality requires LL2.
- Other QED protocol modules can use the declared lifecycle and packet APIs when they need an LL2 connection backed by the core driver.
- The `extern const struct qed_ll2_ops qed_ll2_ops_pass` symbol is the handoff point from this internal implementation to the public LL2 operation table.

## Risks

- The fixed handle split allows only three legacy PF LL2 connections and one context-based PF connection; changing constants affects allocation behavior and queue ID calculations in the implementation.
- `struct qed_ll2_tx_packet` uses a flexible array, so allocation must always use the same `tx_max_bds_per_packet` sizing assumed by later descriptor indexing.
- Queue structures mix spinlock-protected lists, firmware consumer pointers, chains, and doorbell/register addresses; initialization order is important before completions or producer updates can run.
- `struct qed_ll2_info::b_active` is protected by the connection mutex, while Rx/Tx descriptor queues use spinlocks; callers must respect the lock split.
- The header exposes opaque `void *cxt` APIs, so type safety depends on callers passing a valid `struct qed_hwfn *`.

## Test/Build Signals

- Build signal: `qed_ll2.c` and `qed_main.c` should compile with these declarations without duplicate or missing prototypes.
- ABI/layout signal: changes to `struct qed_ll2_rx_packet`, `struct qed_ll2_tx_packet`, or queue fields should be checked against all direct field users in `qed_ll2.c`.
- Lifecycle signal: a valid test path should allocate, establish, terminate, release, and free LL2 connections without leaving active handles.
- Packet signal: Rx and Tx submission paths should exercise descriptor list movement across free, posting/sending, and active queues using the fields declared here.
