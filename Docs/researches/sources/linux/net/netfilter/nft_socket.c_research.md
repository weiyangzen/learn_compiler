# Research: sources/linux/net/netfilter/nft_socket.c

## Purpose
`nft_socket.c` implements the nftables `socket` expression, which looks up the socket associated with a packet and stores selected socket properties into nft registers. It supports transparent socket state, socket mark, wildcard bind detection, and optional cgroup v2 ID extraction.

## Important APIs/Data Structures
`struct nft_socket` stores the selected `enum nft_socket_keys`, cgroup level information, output length, and destination register. Runtime helpers include `nft_socket_eval()`, `nft_socket_do_lookup()`, `nft_socket_wildcard()`, and cgroup-specific helpers guarded by `CONFIG_SOCK_CGROUP_DATA`. Netlink handling uses `nft_socket_policy`, `nft_socket_init()`, `nft_socket_dump()`, and `nft_socket_validate()`.

## Control Flow
Evaluation starts from `skb->sk` if it belongs to the packet net namespace, otherwise performs a slow socket lookup using the input device and packet family. If no socket is found, evaluation breaks. For transparent state it stores `inet_sk_transparent()`. For mark and wildcard it requires a full socket; mark reads `sk_mark`, while wildcard checks IPv4 or IPv6 receive address against any-address. For cgroup v2 it locates the configured ancestor level and stores the cgroup ID. Looked-up sockets not originally attached to the skb are released with `sock_gen_put()`.

Initialization validates family support, parses the socket key, determines result length, handles cgroup subtree-relative level conversion, and validates the destination register. Validation allows IPv4, IPv6, and inet families on prerouting, local-in, and local-out hooks.

## Dependencies
The file depends on nf_tables, nf_socket slow lookup helpers, inet socket structures, TCP/socket helpers, optional cgroup socket data, namespace checks, and register parsing/dumping.

## Integration Points
The expression registers as `"socket"` and is commonly used in transparent proxying, socket mark matching, local delivery decisions, and cgroup-aware packet policy. It can consume sockets already attached by the stack or perform its own lookup.

## Risks
Socket references must be released only when obtained by the expression, not when using `skb->sk`. Non-full sockets cannot expose mark, wildcard, or cgroup data. Cgroup level conversion depends on the current process namespace during rule insertion, not packet context. Slow lookup requires an input device and supports only IPv4/IPv6/inet families.

## Test/Build Signals
Tests should cover attached socket and slow lookup paths, namespace mismatch fallback, transparent sockets, socket marks, wildcard IPv4 and IPv6 binds, cgroup v2 level extraction and invalid levels, unsupported families, missing input device, hook validation, and register dump output.
