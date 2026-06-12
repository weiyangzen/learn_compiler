# Research: sources/linux/net/netfilter/xt_TEE.c

## Purpose
`xt_TEE.c` implements the `TEE` target, duplicating matched packets to a configured gateway and optional output interface while allowing the original packet to continue.

## Important APIs/Data Structures
`struct xt_tee_tginfo` provides gateway and optional interface name with hidden `priv`. Kernel `struct xt_tee_priv` stores list membership, target info pointer, and cached output ifindex. Per-net `struct tee_net` stores all private entries protected by a mutex.

## Control Flow
Checkentry rejects zero gateways, validates optional interface string termination, allocates private state, resolves the current ifindex, links it into per-net state, and increments `xt_tee_enabled`. Runtime calls `nf_dup_ipv4()` or `nf_dup_ipv6()` with the gateway and cached ifindex, then continues. A netdevice notifier updates cached ifindexes on register, unregister, and rename. Destroy removes private state and decrements the static key.

## Dependencies
The file depends on x_tables, per-net generic storage, netdevice notifier APIs, IPv4/IPv6 duplicate helpers, route headers, and the exported `xt_tee_enabled` static key.

## Integration Points
It registers revision-1 `TEE` targets for IPv4 and optional IPv6. It interacts with x_tables core recursion handling through `xt_tee_enabled`.

## Risks
Interface names can change asynchronously, so notifier handling must keep cached ifindexes coherent. The target must not clone to an all-zero gateway. Per-net list lifetime and static key increments must be balanced on check/destroy.

## Test/Build Signals
Build with IPv4/IPv6 dup helpers. Test gateway validation, interface lookup, interface rename/unregister/register updates, packet duplication, namespace teardown, and static key balance after rule deletion.
