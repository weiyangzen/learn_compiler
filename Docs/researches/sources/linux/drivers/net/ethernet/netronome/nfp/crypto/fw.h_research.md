# Research: sources/linux/drivers/net/ethernet/netronome/nfp/crypto/fw.h

## Purpose
`fw.h` defines the firmware ABI structures for NFP crypto CCM messages, primarily TLS 1.2 AES-GCM offload. It is the shared schema used by `tls.c` to build reset/add/delete/update requests and parse firmware replies.

## Important APIs/data structures
The opcode constants `NFP_NET_CRYPTO_OP_TLS_1_2_AES_GCM_128_ENC` and `_DEC` identify TX encryption and RX decryption operations in firmware capability and enable bitmaps.

`struct nfp_net_tls_resync_req` is the firmware-to-host resync request payload. It contains a firmware handle, TCP sequence number, and L3/L4 packet offsets used by `nfp_net_tls_rx_resync_req()`.

`struct nfp_crypto_reply_simple` and `struct nfp_crypto_reply_add` wrap CCM headers with firmware error codes and, for add, the returned handle. Request structs include `nfp_crypto_req_reset`, `nfp_crypto_req_add_v4`, `nfp_crypto_req_add_v6`, `nfp_crypto_req_del`, and `nfp_crypto_req_update`.

`struct nfp_crypto_req_add_front` uses `struct_group_tagged()` and a `static_assert()` to ensure all fixed front-header fields stay inside the grouped layout that is embedded by the IPv4 and IPv6 add requests. The flexible `l3_addrs[]` area is followed by `struct nfp_crypto_req_add_back` in the concrete v4/v6 request structures.

## Control flow
This file is declarative. Its layout controls how `tls.c` serializes CCM mailbox messages: add requests place endpoint/opcode/key length/IP version/VLAN/L4 protocol in the front, addresses in the middle, and ports, key, salt, IV, record number, and TCP sequence in the back. Delete and update requests address existing firmware handles.

## Dependencies
The header includes `../ccm.h` for `struct nfp_ccm_hdr`. It uses kernel bitfield macros such as `GENMASK()` for the packed `ipver_vlan` field and relies on endian-annotated integer types for firmware ABI stability.

## Integration points
The structures are consumed by the TLS offload implementation when sending `NFP_CCM_TYPE_CRYPTO_*` messages over the CCM mailbox. `nfp_net_tls_resync_req` is consumed on the receive side when firmware asks the host TLS core to resynchronize RX record state.

## Risks
These layouts are firmware ABI, so field reordering, padding changes, or endian mistakes can break hardware communication. The add-front flexible layout is especially sensitive because `key_len` spans non-address bytes plus address bytes. `NFP_NET_TLS_VLAN_UNUSED` is encoded as 4095; changing that convention would alter how firmware keys flows.

## Test/build signals
Build signals include the `static_assert()` for add-front layout and compile coverage under `CONFIG_TLS_DEVICE`. Runtime signals include successful TLS reset/add/update/delete CCM exchanges, nonzero add handles, firmware error replies, and RX resync requests that match an existing socket and handle.
