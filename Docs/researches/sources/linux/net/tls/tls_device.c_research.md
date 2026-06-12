# Research: sources/linux/net/tls/tls_device.c

## Purpose

`tls_device.c` implements kernel TLS hardware offload support. It configures TX and RX offload on capable netdevices, tracks TLS record metadata for retransmission and fallback, handles device resynchronization, switches offload off when devices go down, and manages offload context lifetime.

## Important APIs/Data Structures

- Global state includes `device_offload_lock`, `destruct_wq`, `tls_device_list`, `tls_device_down_list`, `tls_device_lock`, and `dummy_page`.
- TX offload state is accessed through `struct tls_offload_context_tx`, including record lists, open record, AEAD fallback context, destruct work, locks, sequence hints, and scatterlists.
- RX offload state is accessed through `struct tls_offload_context_rx`, including resync type, next-hint state, async resync state, and degraded flags.
- Exported APIs include `tls_device_sk_destruct()`, `tls_offload_tx_resync_request()`, and `tls_get_record()`.
- Core APIs include `tls_device_sendmsg()`, `tls_device_splice_eof()`, `tls_device_write_space()`, `tls_set_device_offload()`, `tls_set_device_offload_rx()`, `tls_device_offload_cleanup_rx()`, `tls_device_rx_resync_new_rec()`, `tls_device_decrypted()`, `tls_device_init()`, and `tls_device_cleanup()`.

## Control Flow

TX setup in `tls_set_device_offload()` finds the route's lowest netdevice, verifies `NETIF_F_HW_TLS_TX`, accepts only TLS 1.2 offloadable ciphers, initializes protocol and TX sequence state, allocates a start-marker record and TX offload context, initializes software fallback crypto, enables TCP ack cleanup, fences the write queue, calls the driver's `tls_dev_add()`, attaches the TLS context to the device list, and installs `tls_validate_xmit_skb` as the socket transmit validator.

TX send calls `tls_device_sendmsg()`, processes control messages for record type, then `tls_push_data()` builds TLS records in page frags. Records reserve header space, copy or splice plaintext, append tag placeholder space, fill TLS headers, add record metadata to the offload list, advance record sequence numbers, and push scatterlists through the normal TCP send path with decrypted-send flags. ACK cleanup removes fully acknowledged record metadata.

RX setup in `tls_set_device_offload_rx()` verifies `NETIF_F_HW_TLS_RX`, allocates RX offload state, installs software receive resources, calls driver `tls_dev_add()`, and attaches the context. RX record parsing calls `tls_device_decrypted()` to decide whether a record is already decrypted, encrypted, mixed, degraded after device down, or needs software reencryption/decryption handling. Resync is driven by driver requests, core next-record hints, or async logs in `tls_device_rx_resync_new_rec()`.

On `NETDEV_DOWN`, the notifier blocks new offloads, moves contexts off the active list, switches TX validation to software fallback, clears the device pointer, marks RX degraded, synchronizes network readers, calls driver `tls_dev_del()` for active directions, and either leaves context cleanup to socket destruction or completes it if the last ref was held by the down path.

## Dependencies

- TLS internals from `tls.h` and tracepoints from `trace.h`.
- Netdevice TLS driver operations: `tls_dev_add`, `tls_dev_del`, and optional `tls_dev_resync`.
- TCP helpers for write sequence, collapse fences, clean-acked callbacks, send path validation, and receive in-queue state.
- Crypto AEAD fallback initialization through `tls_sw_fallback_init()` and fallback transmit validation in `tls_device_fallback.c`.
- Kernel RCU, refcount, workqueue, notifier, page-frag, scatterlist, and socket locking infrastructure.

## Integration Points

- The base TLS socket layer calls TX/RX offload setup and cleanup through declarations in `tls.h`.
- Netdevice drivers implement `tlsdev_ops` and advertise `NETIF_F_HW_TLS_TX` or `NETIF_F_HW_TLS_RX`.
- The TCP transmit path calls `sk_validate_xmit_skb`, which is set to hardware validation or software fallback.
- `tls_device_fallback.c` calls `tls_get_record()` to map retransmitted TCP sequence numbers back to TLS records.

## Risks

- Device down races are central: offload setup, xmit validation, driver resync, and context destruction all synchronize through locks, RCU, refcounts, and `synchronize_net()`.
- TX record metadata must not be freed before retransmission and fallback paths finish using it.
- Partial records and non-data record types require careful error handling to avoid sending malformed TLS records.
- RX mixed decrypted/encrypted SKBs require reencryption/decryption repair to preserve software TLS semantics.
- Only offloadable TLS 1.2 ciphers are accepted; unsupported versions or driver capability mismatches must fail cleanly.

## Test/Build Signals

- Build requires `CONFIG_TLS_DEVICE`, `SOCK_VALIDATE_XMIT`, decrypted-SKB support, and driver TLS operation declarations.
- TX tests should cover offload setup, normal send, `MSG_MORE`, splice pages, partial-record flushing, retransmission lookup, ACK cleanup, and software fallback when routing changes.
- RX tests should cover device-decrypted, encrypted fallback, mixed SKBs, resync modes, and cleanup.
- Device notifier tests should bring a TLS-offload device down while sockets are active and verify fallback, driver deletion, workqueue flushing, and no context leaks.
