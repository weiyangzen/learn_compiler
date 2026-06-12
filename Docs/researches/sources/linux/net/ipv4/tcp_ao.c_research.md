# Research: sources/linux/net/ipv4/tcp_ao.c

## Purpose

`tcp_ao.c` implements TCP Authentication Option support as described by RFC 5925 for the Linux TCP stack. It manages Master Key Tuples, derives per-connection traffic keys, computes and verifies AO MACs on TCP segments, handles key rotation and sequence-number extension state, filters selected ICMP errors for AO-protected sockets, copies AO state across handshakes and time-wait sockets, and implements the AO socket options used to add, delete, inspect, and repair AO state.

## Important APIs/Data Structures

- `DEFINE_STATIC_KEY_DEFERRED_FALSE(tcp_ao_needed, HZ)` gates AO fast-path checks so normal unsigned TCP avoids unnecessary overhead when no AO socket exists.
- `struct tcp_ao_info` is the per-socket AO state container. It owns the MKT hlist, reference count, current send key, receive-next key, local/remote ISNs, send/receive SNE values, policy flags such as `ao_required` and `accept_icmps`, and aggregate counters.
- `struct tcp_ao_key` represents one MKT: address family/prefix, SendID/RecvID, optional L3 ifindex binding, key flags, algorithm/signature-pool id, MAC/digest sizes, raw key bytes, cached send/receive traffic keys, packet counters, and RCU linkage.
- Lookup helpers include `tcp_ao_do_lookup()`, `tcp_ao_established_key()`, `tcp_v4_ao_lookup()`, and `tcp_v4_ao_lookup_rsk()`. They match keys by address/prefix, family, L3 domain, SendID, and RecvID, with IPv4-mapped IPv6 handling.
- Key derivation helpers include `tcp_ao_calc_traffic_key()`, `tcp_v4_ao_calc_key()`, `tcp_v4_ao_calc_key_sk()`, `tcp_v4_ao_calc_key_rsk()`, and `tcp_ao_cache_traffic_keys()`.
- MAC generation and verification use `tcp_ao_hash_hdr()`, `tcp_ao_hash_skb()`, `tcp_v4_ao_hash_skb()`, `tcp_v4_ao_synack_hash()`, `tcp_ao_transmit_skb()`, `tcp_inbound_ao_hash()`, and `tcp_ao_verify_hash()`.
- Lifecycle helpers include `tcp_ao_destroy_sock()`, `tcp_ao_time_wait()`, `tcp_ao_connect_init()`, `tcp_ao_established()`, `tcp_ao_finish_connect()`, and `tcp_ao_copy_all_matching()`.
- User APIs are implemented by `tcp_v4_parse_ao()`, `tcp_parse_ao()`, `tcp_ao_get_mkts()`, `tcp_ao_get_sock_info()`, `tcp_ao_set_repair()`, and `tcp_ao_get_repair()`.

## Control Flow

Adding AO state starts from `TCP_AO_ADD_KEY` through `tcp_v4_parse_ao()` and `tcp_ao_add_cmd()`. The command is copied from userspace, address/prefix/family/ifindex fields are validated, MD5 conflicts are rejected, duplicate overlapping SendID/RecvID keys are rejected, a crypto signature pool is allocated, the key material and MAC length are validated in `tcp_ao_parse_crypto()`, and the key is linked into the socket AO hlist. The first AO key enables the static branch, disables GSO for the socket, and publishes `tp->ao_info` via RCU.

Connection setup narrows and prepares AO state. `tcp_ao_connect_init()` removes keys that do not match the chosen peer, selects current/rnext keys, records the local ISN, and adds AO option length to the TCP header. `tcp_ao_established()` and `tcp_ao_finish_connect()` cache both send and receive traffic keys after ISNs are known. Passive open uses `tcp_ao_syncookie()` to remember AO key IDs in request sockets and `tcp_ao_copy_all_matching()` to copy matching keys and cached traffic keys into the accepted child socket.

Transmit flow calls `tcp_ao_transmit_skb()` with the selected key and AO option location. SYN packets may require temporary traffic-key derivation because the peer ISN is not always known yet; established packets use cached send traffic keys. The function computes SNE from send state, then dispatches to the address-family hash callback to write the MAC into the AO option.

Receive flow enters from `tcp_inbound_hash()` in `tcp.c` when an AO option is parsed. `tcp_inbound_ao_hash()` retrieves socket AO state, picks the expected key from `rnext_key`, established-key lookup, request-socket state, or peer address/key ID lookup, derives transient traffic keys for handshake states, computes SNE, and calls `tcp_ao_verify_hash()`. Successful verification updates global and per-key good counters. Mismatched MAC lengths, missing keys, bad MACs, and unexpected AO state increment counters and return specific skb drop reasons.

Deleting or reconfiguring state flows through `tcp_ao_del_cmd()` and `tcp_ao_info_cmd()`. Deletion validates the target key and may require replacement current/rnext keys before unlinking. Non-async deletion waits for an RCU grace period and refuses to free a key still referenced as current or rnext. Info commands update AO-required/ICMP policy, counters, and current/rnext selection. Repair options replace ISN/SNE state and recache traffic keys for checkpoint/restore style flows.

## Dependencies

This file depends on Linux crypto ahash APIs, `tcp_sigpool` scratch/request pooling, RCU hlist traversal, socket memory accounting, IPv4 and optional IPv6 address helpers, TCP request/timewait/full-socket structures, TCP tracepoints, ICMP constants, L3 master device lookup, and MD5 key lookup helpers for mutual exclusion with TCP-MD5. It expects callers to hold the socket lock for setsockopt paths and to use RCU protection on packet receive/hash paths.

## Integration Points

`tcp.c` integrates AO through `do_tcp_setsockopt()`, `do_tcp_getsockopt()`, `tcp_inbound_hash()`, and TCP repair options. TCP output code uses `tcp_ao_transmit_skb()` and address-family callbacks to fill AO options. TCP input and request-socket creation use `tcp_inbound_ao_hash()`, `tcp_ao_syncookie()`, and `tcp_ao_copy_all_matching()` to keep AO requirements consistent from SYN through established child sockets. IPv6 support is partly delegated to IPv6-specific AO helpers through `tp->af_specific` and conditional `CONFIG_IPV6` branches.

AO state also integrates with time-wait via `tcp_ao_time_wait()`/`tcp_ao_destroy_sock()`, ICMP handling via `tcp_ao_ignore_icmp()`, and TCP repair/checkpoint-restore via `TCP_AO_REPAIR`. User-visible key and socket info are exposed through `TCP_AO_GET_KEYS` and `TCP_AO_INFO`.

## Risks

The main correctness risks are cryptographic context construction, key lookup specificity, and lifetime management. A wrong address order, ISN order, SNE value, excluded-option handling, or MAC offset will make peers reject packets. Overlapping key IDs for intersecting connection identifiers must remain impossible. RCU deletion is subtle because receive paths can hold keys while setsockopt deletes or changes current/rnext pointers.

Security-sensitive paths must continue to clear output hashes on crypto errors, use `crypto_memneq()` for MAC comparison, validate all reserved userspace fields, reject AO/MD5 coexistence for the same peer, and free key material with sensitive-free helpers. Handshake and reset handling are especially delicate because not all ISNs or traffic keys are available in every state. Syncookie and listener async-delete paths must not let a connection silently downgrade from AO-protected to unsigned.

## Test/Build Signals

Build coverage depends on `CONFIG_TCP_AO`, with additional IPv6 branches under `CONFIG_IPV6` and MD5 conflict checks under `CONFIG_TCP_MD5SIG`. Compile/link signals include availability of crypto algorithms such as `cmac(aes)`, `tcp_sigpool` helpers, TCP tracepoints, and address-family AO callbacks.

Runtime signals include successful `TCP_AO_ADD_KEY`, `TCP_AO_DEL_KEY`, `TCP_AO_INFO`, `TCP_AO_GET_KEYS`, and `TCP_AO_REPAIR` operations; AO-protected active and passive opens; key rotation through RNext; syncookie handshakes; time-wait teardown; AO-required rejection of unsigned packets; malformed AO option rejection; MD5/AO conflict rejection; ICMP ignore counters; and packet good/bad/key-not-found counters changing as expected.
