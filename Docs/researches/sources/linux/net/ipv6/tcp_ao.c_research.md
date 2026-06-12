# Research: sources/linux/net/ipv6/tcp_ao.c

## Purpose

`tcp_ao.c` provides IPv6-specific TCP Authentication Option helpers. It derives IPv6 traffic keys, looks up matching AO master keys for sockets and request sockets, hashes IPv6 pseudoheaders and skbs, parses IPv6 AO socket options, and computes SYN-ACK AO hashes.

## Important APIs/Data Structures

- `tcp_v6_ao_calc_key()` builds the RFC5925 KDF input block using IPv6 source/destination addresses, ports, initial sequence numbers, label `"TCP-AO"`, and digest length.
- `tcp_v6_ao_calc_key_skb()`, `tcp_v6_ao_calc_key_sk()`, and `tcp_v6_ao_calc_key_rsk()` adapt key derivation to skb, full socket, and request socket state.
- `tcp_v6_ao_lookup()` and `tcp_v6_ao_lookup_rsk()` resolve AO keys using IPv6 peer address and L3 master index.
- `tcp_v6_ao_hash_pseudoheader()` hashes the IPv6 TCP pseudoheader into a TCP signature pool request.
- `tcp_v6_ao_hash_skb()`, `tcp_v6_parse_ao()`, and `tcp_v6_ao_synack_hash()` delegate common AO hashing, socket option parsing, and SYN-ACK hash generation for AF_INET6.

## Control Flow

Traffic key derivation starts by acquiring a TCP signature pool with `tcp_sigpool_start()`. The scratch buffer is populated with a packed KDF input block containing counter, label, IPv6 AO context, and output length in bits. `tcp_ao_calc_traffic_key()` derives the key, then `tcp_sigpool_end()` releases the pool.

Socket and request-socket wrappers supply addresses and ports in send or receive order. Lookup wrappers compute the L3 master index from the bound interface or request input interface and pass an AF_INET6 address union into `tcp_ao_do_lookup()`. Hashing uses an IPv6 pseudoheader containing source, destination, TCP length, and protocol, then common TCP-AO code hashes the full skb or header.

SYN-ACK hashing allocates a temporary traffic key buffer, derives the request-socket key with `tcp_v6_ao_calc_key_rsk()`, hashes the skb with AF_INET6 context, and frees the buffer before returning.

## Dependencies

The file depends on crypto ahash, TCP signature pools, common TCP-AO key and hash helpers, IPv6 headers, request socket address storage, L3 master device indexing, socket option parsing, and kernel memory allocation in atomic context for SYN-ACK hashing.

## Integration Points

`tcp_ipv6.c` wires these helpers into `tcp_request_sock_ipv6_ops` and `tcp_sock_ipv6_specific`, allowing IPv6 TCP listen, connect, reset, ACK, and SYN-ACK paths to authenticate segments with TCP-AO. Syncookie and request-socket paths use the request-specific key derivation helpers.

## Risks

Address, port, and ISN direction must match send versus receive traffic-key derivation, or peers will compute different MACs. The KDF input block is packed and scratch-backed, so structure size and alignment must stay consistent with common AO code. Lookup must use the correct L3 master index for VRF-bound sockets. SYN-ACK hashing allocates with `GFP_ATOMIC` and can fail under pressure; callers must treat that as authentication failure.

## Test/Build Signals

Build with `CONFIG_TCP_AO`. Runtime signals include IPv6 AO key add/delete socket options, established send and receive authentication, SYN/SYN-ACK request-socket authentication, VRF/L3 master key matching, v6-mapped interactions through TCPv6 code, and negative tests for wrong key IDs, wrong address direction, and allocation failure in SYN-ACK hashing.
