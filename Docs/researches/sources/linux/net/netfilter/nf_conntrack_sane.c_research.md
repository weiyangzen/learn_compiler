# Research: sources/linux/net/netfilter/nf_conntrack_sane.c

## Purpose
This module implements the SANE scanner protocol conntrack helper. It watches the TCP control connection for `SANE_NET_START` requests and successful replies, then creates an expectation for the server-provided data port.

## Important APIs/Data Structures
- `help()` is the helper callback registered for IPv4 and IPv6 TCP SANE ports.
- `struct sane_request` models the RPC code and handle for client requests.
- `struct sane_reply_net_start` models reply status, reserved zero field, and returned data port.
- `struct nf_ct_sane_master` stores helper state, especially `SANE_STATE_START_REQUESTED`.
- `sane_exp_policy` allows one expected connection with a five-minute timeout.

## Control Flow
The helper ignores traffic until the TCP control connection is established and has payload. In the original direction, it only accepts a payload exactly matching `struct sane_request`; if the RPC code is `SANE_NET_START`, it records that the next reply is interesting, otherwise it resets to normal state.

In the reply direction, it only parses when a start request was recorded. It resets state to normal, validates minimum reply size, successful status, and zero reserved field, then allocates an expectation for a TCP connection from the original client to the original server at the reply-provided port. Failure to allocate or add the expectation drops the packet.

## Dependencies
Dependencies include TCP parsing, conntrack helper and expectation APIs, SANE protocol constants, and helper master extension storage.

## Integration Points
Module init registers helper instances for configured ports, defaulting to `SANE_PORT`, for both AF_INET and AF_INET6. The helper name is `sane` and the module exports no symbols.

## Risks
The parser assumes the request payload is exactly the request structure and does not handle segmented control messages beyond what is present in the skb. It drops successful replies when expectation insertion fails, which preserves helper correctness but can interrupt scanning. The file notes IPv4/IPv6 tracking configurability as a future concern.

## Test/Build Signals
Useful tests include default and configured port registration, IPv4/IPv6 helper matching, non-START requests, segmented or short replies, unsuccessful replies, nonzero reserved field, successful expectation creation, and expectation insertion failure paths.
