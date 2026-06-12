# Research: sources/linux/net/nfc/nci/core.c

## Purpose

`core.c` implements the NFC Controller Interface core. It provides serialized NCI requests, device open/close, reset/init/discovery flows, NFC operation callbacks, data/control workqueues, device registration, packet validation, command send helpers, and dispatch hooks for core and proprietary responses/notifications.

## Important APIs and Data Structures

- Request/command APIs: `nci_req_complete()`, `nci_prop_cmd()`, `nci_core_cmd()`, `nci_core_reset()`, `nci_core_init()`, `nci_set_config()`, `nci_nfcee_discover()`, `nci_nfcee_mode_set()`, `nci_core_conn_create()`, `nci_core_conn_close()`, and `nci_nfcc_loopback()`.
- Device APIs: `nci_allocate_device()`, `nci_free_device()`, `nci_register_device()`, `nci_unregister_device()`, `nci_recv_frame()`, `nci_send_frame()`, and `nci_send_cmd()`.
- Worker paths: `nci_cmd_work()`, `nci_tx_work()`, and `nci_rx_work()`, plus command/data timers.
- `nci_nfc_ops` adapts NCI to `struct nfc_ops`.

## Control Flow

NCI requests use `__nci_request()` to serialize command sequences, run a request callback, wait for completion/timeout, and propagate status. Device open powers the controller through driver ops, reset/init commands, optional setup, and state flags. NFC polling maps requested protocols into NCI discovery parameters, starts RF discovery, and later notification handling activates targets.

Outbound commands are queued to `cmd_q` and sent by `nci_cmd_work()`. Data packets are queued to `tx_q` and sent by `nci_tx_work()` with credit/timer control. `nci_rx_work()` validates packet size and routes by NCI packet type to response, notification, or data handlers.

## Dependencies

The file depends on public NCI headers, NFC core APIs, workqueues, timers, sk_buff queues, completions/waiting, device locks, NCI opcode/group macros, and driver-provided `struct nci_ops`/driver ops.

## Integration Points

`rsp.c`, `ntf.c`, and `data.c` provide packet-specific handlers reached from RX dispatch. `hci.c` uses core connection APIs for NCI HCI channels. Transport drivers call `nci_recv_frame()` for inbound packets and implement `send`, `open`, `close`, setup, and optional firmware/security-element callbacks.

## Risks

Request serialization and command timers must keep `cmd_cnt`, state flags, and completions consistent. Packet validation only gates minimum header and payload size before dispatch. Device teardown must stop work/timers and purge queues while transports may still deliver frames. Discovery and activation state flags are protocol-sensitive and can leave polling active if errors are mishandled.

## Test and Build Signals

Signals include NCI module build, successful reset/init/open/close, command timeout recovery, RF discovery start/stop, target activation/deactivation, data exchange callback completion, proprietary response/notification dispatch through driver ops, queue purge on unregister, and no workqueue/timer activity after device removal.
