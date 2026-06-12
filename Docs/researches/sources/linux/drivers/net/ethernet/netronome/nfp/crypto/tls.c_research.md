# Research: sources/linux/drivers/net/ethernet/netronome/nfp/crypto/tls.c

## Purpose
`tls.c` implements NFP kTLS device offload for TLS 1.2 AES-GCM-128. It programs firmware crypto contexts through CCM mailbox messages, enables/disables firmware crypto opcodes as connections appear or disappear, handles TX/RX resync, and registers kernel `tlsdev_ops`.

## Important APIs/data structures
Firmware messages come from `crypto/fw.h`: reset, add v4/v6, delete, update, simple replies, add replies, and RX resync requests. `struct nfp_net_tls_offload_ctx` stores firmware handles in the kernel TLS driver context and tracks TX `next_seq`.

The kernel-facing operations are `nfp_net_tls_add()`, `nfp_net_tls_del()`, and `nfp_net_tls_resync()` in `nfp_net_tls_ops`. Public entry points are `nfp_net_tls_init()` and `nfp_net_tls_rx_resync_req()`.

Connection counters `nn->ktls_tx_conn_cnt` and `nn->ktls_rx_conn_cnt` gate firmware opcode enable bits via `nfp_net_crypto_set_op()`. Only zero-to-one and one-to-zero transitions trigger `NFP_NET_CFG_UPDATE_CRYPTO`.

## Control flow
Initialization verifies that firmware advertises TLS crypto opcodes and required CCM mailbox message types, checks the mailbox can hold the largest add request, sends a crypto reset, clears the firmware crypto-enable bitmap, reconfigures crypto, advertises RX/TX TLS netdev features according to firmware op bits, and assigns `netdev->tlsdev_ops`.

Adding a TLS context validates cipher support and socket family, increments the connection counter, allocates a CCM SKB, fills the add request with opcode, synthetic TX connection ID or RX five-tuple, ports, TCP sequence, key, IV, salt, and record number, and sends `NFP_CCM_TYPE_CRYPTO_ADD`. It keeps an extra SKB reference so key material can be zeroed after mailbox communication. Firmware errors remove the connection count and may log hardware table full. A valid nonzero firmware handle is copied into the TLS driver context.

Deleting a context decrements the counter and sends a delete request for the stored handle. TX resync sends a synchronous update and updates `next_seq`; RX resync posts an asynchronous update or resync message and increments resync counters. Firmware-originated RX resync requests parse packet offsets, look up the TCP socket by IPv4/IPv6 tuple, validate RX device offload and optional handle, then call `tls_offload_rx_resync_request()`.

## Dependencies
The file depends on the kernel TLS device API, socket lookup helpers, IPv4/IPv6 headers and socket state, CCM mailbox helpers, NFP TLV capabilities, control BAR reconfig, and TLS cipher constants. IPv6-specific paths are conditional on `CONFIG_IPV6`.

## Integration points
`nfp_net_tls_init()` is called during NFP netdev setup. The TLS core calls the registered `tlsdev_ops` when userspace enables TLS offload on sockets. Firmware sends RX resync requests into the driver using `struct nfp_net_tls_resync_req`, and the data path observes `nn->dp.ktls_tx` to know whether TX TLS offload is active.

## Risks
Key material is briefly present in SKB storage and relies on the CCM mailbox not reallocating the SKB after the extra reference is taken; the code warns and zeroes only when bounds checks pass. The connection-count update is protected by the control BAR lock and must roll back on reconfig failure. RX resync request parsing trusts firmware-provided offsets after minimal bounds checks; malformed offsets are counted and ignored. TX add uses synthetic address identity rather than socket tuple, so key construction must remain consistent with firmware lookup expectations.

## Test/build signals
Build coverage requires `CONFIG_TLS_DEVICE`. Runtime signals include TLS feature bits on the netdev, successful reset/add/delete/update CCM commands, table-full accounting in `ktls_no_space`, RX resync request/ignored counters, TX `next_seq` updates, and correct feature disable when firmware lacks opcodes, mailbox message types, or mailbox size.
