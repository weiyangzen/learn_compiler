# Research: sources/linux/drivers/platform/raspberrypi/vchiq-interface/vchiq_core.c

## Purpose
This is the protocol core for VCHIQ, the shared-memory message and bulk-transfer transport between the ARM host and Raspberry Pi VideoCore firmware. It manages services, connection state, slots, quotas, synchronous messages, bulk pagelists, callbacks, and state dumping.

## Important APIs/Data Structures
- Message IDs and helpers such as `VCHIQ_MAKE_MSG()`, `VCHIQ_MSG_TYPE()`, and `MAKE_OPEN()` encode protocol type and ports.
- `struct vchiq_open_payload` and `struct vchiq_openack_payload` carry service negotiation metadata.
- Service lookup APIs include `find_service_by_handle()`, `find_service_for_instance()`, `find_service_by_port()`, and iteration helpers.
- Core lifecycle APIs include `vchiq_init_slots()`, `vchiq_init_state()`, `vchiq_add_service_internal()`, `vchiq_open_service_internal()`, `vchiq_connect_internal()`, `vchiq_shutdown_internal()`, `vchiq_close_service()`, and `vchiq_remove_service()`.
- Data APIs include `vchiq_queue_message()`, `vchiq_queue_kernel_message()`, `vchiq_bulk_xfer_blocking()`, `vchiq_bulk_xfer_callback()`, `vchiq_bulk_xfer_waiting()`, `vchiq_release_message()`, and `vchiq_get_config()`.

## Control Flow
Initialization validates power-of-two protocol constants, formats slot zero, sets local/remote shared-state pointers, initializes mutexes, completions, quotas, and starts slot-handler, recycle, and sync threads. Outbound messages reserve slot space, enforce data and service quotas, copy payloads through callbacks, publish headers, and signal the remote endpoint. The slot-handler waits for remote triggers, handles pending polls, and parses RX slots message by message. OPEN messages find listening services, check versions, and send OPENACK or CLOSE. DATA messages dispatch callbacks and mark claimed headers for later release. Bulk transfers prepare pagelists, match local and remote bulk queues, notify completion or abort, and release pages/fragments. Recycle processing handles freed slots and quota release. Sync processing handles synchronous OPENACK and DATA on the dedicated sync slot.

## Dependencies
The core depends on VCHIQ public structs from Raspberry Pi headers, Linux kthreads, completions, mutexes, spinlocks, RCU, DMA/page pinning helpers, scatter-gather style pagelist handling, and platform hooks implemented in `vchiq_arm.c`.

## Integration Points
The platform layer calls `vchiq_init_slots()` and `vchiq_init_state()`. Kernel clients and the char device use the service, message, bulk, and config APIs. Debugfs uses `vchiq_dump_state()`. Suspend/use-count paths call `vchiq_send_remote_use()` and `vchiq_send_remote_use_active()`.

## Risks
This file is concurrency-heavy: service lifetime uses RCU and krefs, slot reuse relies on memory barriers, and quota accounting must remain balanced. User-controlled message and bulk sizes are validated in callers and here; mistakes can corrupt shared slots or pin pages incorrectly. Protocol version mismatch, firmware boot timing, or unbalanced service state transitions can leave services stuck in closing/opening states.

## Test/Build Signals
Build requires the VCHIQ composite object and Raspberry Pi VCHIQ headers. Runtime signals include successful thread creation during state init, state/debugfs dumps showing connected state and sane slot counts, working service OPEN/OPENACK negotiation, message callbacks, bulk completion notifications, and absence of quota or invalid slot warnings under load.
