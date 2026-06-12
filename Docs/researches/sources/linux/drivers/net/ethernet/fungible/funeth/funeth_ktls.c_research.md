# Research: sources/linux/drivers/net/ethernet/fungible/funeth/funeth_ktls.c

## Purpose
`funeth_ktls.c` implements TX-side kernel TLS device offload support for Fungible Ethernet. It creates a device kTLS resource per netdev, installs `tlsdev_ops`, translates TLS session parameters into Fungible admin KTLS commands, tracks per-socket hardware TLS identifiers, and handles TX resync/delete operations.

## Important APIs/Data Structures
- `fun_ktls_init()` creates the kTLS admin resource, stores `fp->ktls_id`, assigns `netdev->tlsdev_ops`, and enables `NETIF_F_HW_TLS_TX`.
- `fun_ktls_cleanup()` destroys the kTLS resource if one was created.
- `fun_ktls_add()` handles `tls_dev_add`, supports TX direction only, accepts TLS 1.2 AES-GCM-128, sends keying material to hardware, and fills `struct fun_ktls_tx_ctx`.
- `fun_ktls_del()` handles `tls_dev_del` and marks a TLS context for removal in hardware.
- `fun_ktls_resync()` handles `tls_dev_resync`, updating TCP sequence and record sequence state.
- `fun_ktls_ops` is the static `struct tlsdev_ops` installed on the netdev.

## Control Flow
Initialization sends a KTLS create admin command for the port id, then exposes hardware TLS TX capability. Add validates direction, TLS version, and cipher, copies key, IV, salt, record sequence, and starting TCP sequence into a modify request, submits it synchronously, clears the request memory with `memzero_explicit()`, and stores the returned TLS id in the socket's driver context. Delete and resync build shorter modify requests using `offsetof()` to limit the admin payload to fields needed for removal or sequence update. Cleanup destroys the KTLS resource and resets the id to invalid.

## Dependencies
- Included only when `CONFIG_TLS_DEVICE` is enabled via the header.
- Depends on Linux kTLS APIs from `<net/tls.h>`, socket TLS driver context storage, and TLS crypto structures.
- Uses Fungible admin KTLS request/response formats and `fun_submit_admin_sync_cmd()`.
- Per-device TLS counters are stored in `struct funeth_priv` and surfaced by ethtool.

## Integration Points
- `fun_create_netdev()` calls `fun_ktls_init()` as an optional feature; failure is intentionally tolerated.
- `fun_destroy_netdev()` and probe error paths call `fun_ktls_cleanup()`.
- `funeth_tx.c` uses `struct fun_ktls_tx_ctx` to decide whether an skb can be transmitted as hardware TLS or should fall back to software encryption.
- EtHTool statistics report add, delete, and resync counts.

## Risks
- Only TX TLS 1.2 AES-GCM-128 is supported; unsupported directions, versions, or ciphers must fail cleanly.
- Key material is sensitive; the explicit zeroing after add is important and must not be removed.
- Resync sequencing must match the TX path's `next_seq` tracking or packets can be incorrectly offloaded or punted.
- `fun_ktls_init()` has an `int` signature in the enabled case, while the disabled inline stub in the header has `void`; call sites currently ignore the return, but signature drift is a compile/API risk.
- Delete submits a best-effort admin command and ignores errors, so device/driver state can diverge after teardown failures.

## Test/Build Signals
- Build with and without `CONFIG_TLS_DEVICE` should compile the enabled implementation and disabled stubs.
- kTLS TX offload tests should verify AES-GCM-128 sessions are accepted and other ciphers/directions are rejected.
- Packet tests should cover in-order hardware offload, out-of-order fallback, resync, and context deletion.
- EtHTool TLS counters should move after add, delete, resync, fallback, and drop paths.
