# Research: sources/linux/net/nfc/llcp_core.c

## Purpose

`llcp_core.c` implements the NFC LLCP link core. It owns per-device LLCP state, local reference management, SAP allocation, general bytes construction/parsing integration, transmit/receive workers, PDU dispatch, socket routing, service discovery handling, MAC link state transitions, and LLCP device registration.

## Important APIs and Data Structures

- Device/local APIs: `nfc_llcp_find_local()`, `nfc_llcp_local_put()`, `nfc_llcp_register_device()`, `nfc_llcp_unregister_device()`, `nfc_llcp_init()`, and `nfc_llcp_exit()`.
- Socket-list/SAP APIs: `nfc_llcp_sock_link()`, `nfc_llcp_sock_unlink()`, `nfc_llcp_socket_remote_param_init()`, `nfc_llcp_get_sdp_ssap()`, `nfc_llcp_get_local_ssap()`, and `nfc_llcp_put_ssap()`.
- Data path APIs: `nfc_llcp_queue_i_frames()`, `nfc_llcp_send_to_raw_sock()`, `nfc_llcp_recv()`, `nfc_llcp_data_received()`, `nfc_llcp_mac_is_up()`, and `nfc_llcp_mac_is_down()`.
- `llcp_devices` tracks all registered `struct nfc_llcp_local` instances under `llcp_devices_lock`.

## Control Flow

Registration allocates `nfc_llcp_local`, takes an NFC device reference, initializes timers/work/socket lists, builds local general bytes, sets defaults, and links the local object globally. MAC-up records target and mode; initiators schedule transmit work, while targets arm the link timer. The transmit worker sends one queued PDU via `nfc_data_exchange()` or sends SYMM when idle, mirrors frames to raw sockets, and rearms the link timer.

Receive callbacks store `rx_pending`, cancel the link timer, and schedule receive work. The receive worker timestamps/mirrors the PDU, dispatches by LLCP ptype, schedules transmit work, then releases the pending skb. Dispatch handlers route UI, CONNECT, DISC, CC, DM, SNL, AGF, I, RR, and RNR frames to sockets, queues, and service discovery state.

## Dependencies

The file depends on `llcp.h`, local NFC core declarations, sk_buff queues, Linux sockets, krefs, timers, workqueues, rwlocks, spinlocks, bit operations, and `nfc_data_exchange()`.

## Integration Points

`llcp_sock.c` uses the socket-list and SAP APIs. `llcp_commands.c` uses local lookup and transmit queues for PDU construction. The generic NFC core calls LLCP registration and MAC link notification paths, while NFC data exchange calls back into `nfc_llcp_recv()`.

## Risks

Lifetime safety depends on pairing `nfc_llcp_local_get()` with an NFC device reference and `nfc_llcp_local_put()`. Socket release walks multiple lists while coordinating socket locks and rwlocks. Only one `rx_pending` skb is stored per local, so receive serialization assumptions matter. PDU parsing and AGF splitting must handle malformed lengths. Link timers can close sockets or schedule work while queues are active.

## Test and Build Signals

Signals include LLCP socket protocol registration, device register/unregister without UAF, MAC up/down cleanup, SYMM keepalive behavior, CONNECT/CC/DM state transitions, I-frame ack/window handling, SNL service discovery, AGF receive splitting, raw socket mirroring, and clean timer/work cancellation on unregister.
