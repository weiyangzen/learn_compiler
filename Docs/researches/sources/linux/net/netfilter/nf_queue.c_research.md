# Research: sources/linux/net/netfilter/nf_queue.c

## Purpose
`nf_queue.c` implements the core kernel-side packet queue handoff used by `NFQUEUE`. It lets a single queue backend register a `struct nf_queue_handler`, packages packets plus hook state into `struct nf_queue_entry`, preserves references while the packet is outside the normal hook path, and handles failure or bypass semantics.

## Important APIs/Data Structures
- `static const struct nf_queue_handler __rcu *nf_queue_handler` is the single RCU-published queue backend.
- `nf_register_queue_handler()` and `nf_unregister_queue_handler()` install and remove that backend.
- `struct nf_queue_entry` stores the queued `skb`, original hook state, hook index, route-key storage, packet device, and optional bridge physical devices.
- `nf_queue_entry_get_refs()`, `nf_queue_entry_release_refs()`, and `nf_queue_entry_free()` manage device and socket references held while userspace or a backend owns the packet.
- `nf_ip_saveroute()` and `nf_ip6_saveroute()` save route-relevant fields for local output packets so reinjection can detect or perform rerouting if headers or mark changed.
- `nf_queue()` is the exported queue entry point used by the netfilter core when a hook verdict requests queueing.

## Control Flow
A queue backend registers itself with `nf_register_queue_handler()`. When netfilter receives a queue verdict, `nf_queue()` extracts the queue number from the verdict and calls `__nf_queue()`. If no backend is registered, queueing fails with `-ESRCH`; `NF_VERDICT_FLAG_QUEUE_BYPASS` converts that specific failure into a continue signal, otherwise the packet is freed.

`__nf_queue()` determines how much route-key storage is needed for IPv4, IPv6, or other protocol families. If the skb has a prefetched socket pointer that is not normally refcounted, it attempts to take a socket reference and sets `sock_edemux` as the destructor path. It allocates the queue entry, forces a destination reference if needed, copies the hook state, initializes optional bridge physical devices, and takes references to the skb device, hook input and output devices, physical bridge devices, and socket. It then saves IPv4 or IPv6 route information for local output packets and calls the backend `outfn()`. Backend failure releases all held references and returns an error to `nf_queue()`.

`nf_queue_nf_hook_drop()` is a separate exported path that calls the backend `nf_hook_drop()` callback under RCU, allowing queued state for a network namespace to be purged.

## Dependencies
This file depends on the netfilter hook ABI, skb and dst APIs, RCU, device reference helpers, protocol-family headers for IPv4/IPv6/bridge, and `net/netfilter/nf_queue.h` entry definitions. Socket reference handling changes under `CONFIG_INET`, and physical device references are compiled in only when bridge netfilter is enabled.

## Integration Points
- `nfnetlink_queue` is the intended queue backend and registers through `nf_register_queue_handler()`.
- The netfilter hook evaluator calls `nf_queue()` for queue verdicts and expects queued packets to return through reinjection.
- `nf_reinject()` is not defined in this file, but queued packets leaving through `nf_queue()` are documented as required to re-enter through it.
- Reroute data stored by `nf_ip_saveroute()` and `nf_ip6_saveroute()` is consumed through `nf_queue_entry_reroute()` helpers during reinjection.
- Bridge netfilter integration preserves physical ingress and egress devices while packets are queued.

## Risks
Reference accounting is the main risk. Every successful `nf_queue_entry_get_refs()` must be paired with release on failure or final free, and null device pointers must be safe for `dev_hold()` and `dev_put()` use in the surrounding kernel contract. Queueing is intentionally equivalent to drop when no backend exists unless bypass is set, so verdict flags materially affect packet loss behavior. Prefetched socket handling is subtle because non-refcounted sockets require converting the skb destructor path. Route-key sizes are protocol-family dependent; incorrect sizing would corrupt the flexible storage behind `struct nf_queue_entry`.

## Test/Build Signals
The file builds as part of core netfilter queue support and exports symbols used by queue backends. Runtime tests should cover queueing with and without a registered backend, queue-bypass verdicts, backend `outfn()` failure cleanup, IPv4 and IPv6 local-output reroute metadata, bridge physical device retention when configured, and socket-prefetch cases. Observable signals include `-ESRCH` no-handler behavior, skb freeing on non-bypass failures, and backend `nf_hook_drop()` invocation for namespace cleanup.
