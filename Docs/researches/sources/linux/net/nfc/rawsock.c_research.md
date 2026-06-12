# Research: sources/linux/net/nfc/rawsock.c

## Purpose
This file implements AF_NFC raw socket support. It provides connected `SOCK_SEQPACKET` data exchange sockets for NFC targets and privileged `SOCK_RAW` monitor sockets that receive copies of raw NFC traffic with a small metadata header.

## Important APIs and Data Structures
- `rawsock_create()` allocates `struct nfc_rawsock` sockets for `NFC_SOCKPROTO_RAW` and selects either connected data-exchange ops or raw monitor ops.
- `rawsock_connect()` validates `sockaddr_nfc`, gets the NFC device, validates the target index against current targets, activates the target, stores the device reference, and moves the socket to `TCP_ESTABLISHED`.
- `rawsock_sendmsg()` queues outbound payload skbs on `sk_write_queue` and schedules `rawsock_tx_work()`.
- `rawsock_tx_work()` sends one queued skb with `nfc_data_exchange()` and a completion callback.
- `nfc_send_to_raw_sock()` clones frames to all raw monitor sockets with `NFC_RAW_HEADER_SIZE` metadata.
- `rawsock_ops`, `rawsock_raw_ops`, `rawsock_proto`, and `rawsock_nfc_proto` bind this implementation into AF_NFC protocol registration.

## Control Flow
Connected sockets call `connect()` before send. Connect activates the NFC target and holds a device reference until socket destruction. Sending copies userspace payload into an NFC send skb, enqueues it, and starts work if no exchange is active. The work item dequeues one skb, holds the socket, and calls `nfc_data_exchange()`. On completion, the callback prepends an NFC header byte, queues the response to the receive queue, schedules the next TX item if present, or clears `tx_work_scheduled`.

Raw monitor sockets require `CAP_NET_RAW`, cannot connect or send, and are linked into `raw_sk_list`. Any producer calling `nfc_send_to_raw_sock()` clones a shared skb copy for each raw socket, prepending device index, direction, and payload type bits.

## Dependencies
The file depends on AF_NFC protocol registration from `nfc.h`, NFC core device/target/data-exchange APIs, skbuff queues, socket helpers, workqueues, TCP state constants, capabilities, and KCOV remote coverage hooks around asynchronous TX work.

## Integration Points
`rawsock_init()` registers `NFC_SOCKPROTO_RAW` with AF_NFC, and `rawsock_exit()` unregisters it. Connected sockets integrate with core target activation/deactivation and `nfc_data_exchange()`. Monitor sockets integrate with lower NFC paths through the exported `nfc_send_to_raw_sock()`.

## Risks
Socket release must stop TX work before orphaning the socket to avoid callbacks after device teardown; the file explicitly shuts down sends, cancels work, and purges queues. `rawsock_tx_work()` assumes `skb_dequeue()` returns an skb when scheduled, so queue scheduling flags must stay correct. Error reporting shuts down the socket and purges pending writes, which is appropriate but can surprise userspace after any single exchange failure. Target index validation depends on the current target window and can race with target discovery changes unless core locking keeps it stable.

## Test and Build Signals
Build signals include AF_NFC protocol registration and exported `nfc_send_to_raw_sock()` resolution. Runtime tests should cover permission checks for `SOCK_RAW`, connect/send/recv for `SOCK_SEQPACKET`, target activation and deactivation on close, queued multi-packet exchanges, error propagation from `nfc_data_exchange()`, and raw monitor delivery with correct metadata.
