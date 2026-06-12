# Research: sources/linux/drivers/firewire/core-transaction.c

## Purpose
This file implements FireWire asynchronous transaction handling, request/response packet construction, transaction label allocation and timeout, local address handler registration, inbound request dispatch, CSR register emulation, topology-map serving, PHY config packet transmission, module initialization, and core descriptor registration.

## Important APIs/Data Structures
Exports include `fw_cancel_transaction()`, `__fw_send_request()`, `fw_run_transaction()`, `fw_high_memory_region`, `fw_core_add_address_handler()`, `fw_core_remove_address_handler()`, `fw_request_get()`, `fw_request_put()`, `fw_get_response_length()`, `fw_fill_response()`, `fw_send_response()`, `fw_get_request_speed()`, `fw_request_get_timestamp()`, `fw_core_handle_request()`, `fw_core_handle_response()`, and `fw_rcode_string()`. Important internal structures include pending `fw_transaction` lists, `struct fw_request`, `address_handler_list`, built-in handlers for topology map/registers/low memory, and local vendor/model config ROM descriptors.

## Control Flow
Outbound requests allocate a tlabel under the card transaction lock, fill packet headers, add the transaction to the pending list, trace, and call the card driver. Completion maps ACKs to rcodes, starts split-timeout timers for `ACK_PENDING`, or closes transactions immediately. Inbound responses locate matching transactions by source and tlabel, cancel pending packet handling, and invoke callbacks. Inbound requests allocate an `fw_request`, trace it, and dispatch either to exclusive address handlers or special FCP fan-out handlers. Module init creates the FireWire workqueue, registers the bus and char device, installs built-in address handlers, and adds local descriptors.

## Dependencies
It depends on card driver send/cancel/read/write callbacks, timer and completion APIs, RCU-protected address handler lookup, spinlocks, FireWire packet header helpers, PHY packet helpers, cdev PHY packet forwarding, topology-map data from `core-topology.c`, and descriptor/card functions from `core-card.c`.

## Integration Points
`core-device.c` uses `fw_run_transaction()` to read configuration ROM and write broadcast-channel registers. `core-cdev.c` uses address handlers for userspace regions, sends requests/responses, and receives PHY packets. `core-card.c` uses PHY config and transaction APIs for bus management. Hardware drivers deliver inbound packets to `fw_core_handle_request()`/`fw_core_handle_response()`.

## Risks
The visible source snapshot contains duplicated tokens/fragments such as duplicate `case ACK_BUSY_X`, an extra `{` near `lookup_overlapping_address_handler()`, and duplicate `fw_request_get_timestamp()` signature; these are likely compile blockers unless the snapshot is preprocessed or intentionally malformed. Runtime risks center on transaction/tlabel reuse, timer cancellation races, RCU handler lifetime, split-timeout calculation, and address validation. Built-in CSR handlers call `BUG()` for registers expected to be hardware-handled.

## Test/Build Signals
The first signal is successful `firewire-core.o` compilation and module init/exit linking. Runtime signals include correct async request/response trace events, callback completion on ACK/timeout/cancel paths, cdev address handler operation, topology map CSR reads, and clean cleanup of pending transactions. Packet serialization KUnit tests in the directory provide related coverage for header helpers used here.
