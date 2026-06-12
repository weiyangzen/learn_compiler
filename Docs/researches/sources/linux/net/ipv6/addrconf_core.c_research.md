# Research: sources/linux/net/ipv6/addrconf_core.c

## Purpose
`addrconf_core.c` contains small IPv6 address-configuration primitives that must be available even when full IPv6 support is modular or not built into every caller. It exports address type classification, IPv6 address notifier chains, well-known IPv6 address constants, a route-flush function pointer hook, and final destruction for `struct inet6_dev`.

## Important APIs/Data Structures
Exported symbols:

- `void (*__fib6_flush_trees)(struct net *)` is a global function pointer used by other components, notably XFRM-facing paths, to request an expensive IPv6 FIB tree flush when the full IPv6 module has registered an implementation.
- `__ipv6_addr_type(const struct in6_addr *addr)` classifies an IPv6 address and returns a bitmask that combines address kind (`IPV6_ADDR_UNICAST`, `IPV6_ADDR_MULTICAST`, `IPV6_ADDR_ANY`, `IPV6_ADDR_LOOPBACK`, `IPV6_ADDR_LINKLOCAL`, `IPV6_ADDR_SITELOCAL`, `IPV6_ADDR_COMPATv4`, `IPV6_ADDR_MAPPED`) with encoded scope bits.
- `register_inet6addr_notifier()` / `unregister_inet6addr_notifier()` manage the atomic address event notifier chain.
- `inet6addr_notifier_call_chain()` emits address up/down events to atomic listeners.
- `register_inet6addr_validator_notifier()` / `unregister_inet6addr_validator_notifier()` manage a blocking validator notifier chain.
- `inet6addr_validator_notifier_call_chain()` lets validators approve or reject address additions.
- `in6_dev_finish_destroy()` completes destruction of a `struct inet6_dev` after normal teardown has removed addresses, multicast state, and timers.

Exported constants:

- `in6addr_loopback`, `in6addr_any`, `in6addr_linklocal_allnodes`, `in6addr_linklocal_allrouters`, `in6addr_interfacelocal_allnodes`, `in6addr_interfacelocal_allrouters`, and `in6addr_sitelocal_allrouters`.

Local helpers:

- `ipv6_addr_scope2type()` converts an IPv6 multicast or unicast scope value into the type/scope encoding used by `__ipv6_addr_type()`.
- `snmp6_free_dev()` frees per-device IPv6, ICMPv6, and ICMPv6 message MIB allocations.
- `in6_dev_finish_destroy_rcu()` is the RCU callback that frees MIBs and the `inet6_dev` allocation.

## Control Flow
Address classification in `__ipv6_addr_type()` first inspects the leading bits of the first 32-bit word. Most addresses whose first three bits are neither `000` nor `111` are immediately treated as global unicast. It then handles multicast `ff00::/8`, link-local `fe80::/10`, site-local `fec0::/10`, unique-local `fc00::/7`, IPv4-compatible and IPv4-mapped forms under `::/96` and `::ffff:0:0/96`, the unspecified address, and loopback.

Notifier registration is a direct wrapper around kernel notifier APIs. The normal address chain is atomic, so it is suitable for non-blocking address up/down notifications. The validator chain is blocking, allowing address-add validation paths in `addrconf.c` to call listeners that may sleep.

Device destruction in `in6_dev_finish_destroy()` asserts that the address list, multicast list, and router solicitation timer have already been drained. It drops the held `net_device` reference. If the `inet6_dev` is not marked dead it warns and returns without freeing; otherwise it schedules `in6_dev_finish_destroy_rcu()`, which frees SNMP allocations and then the device state after an RCU grace period.

## Dependencies
This file depends on core IPv6 address definitions from `<net/ipv6.h>` and address-configuration types from `<net/addrconf.h>`. It also uses notifier chains, RCU callbacks, exported symbols, `net_device` references, and per-device SNMP allocations that are created by `addrconf.c`.

It is intentionally low-level: higher-level address creation, DAD, netlink, sysctl, and route interactions live in `addrconf.c`, while this file provides reusable primitives and exports stable symbols.

## Integration Points
`addrconf.c` calls `__ipv6_addr_type()` indirectly through `ipv6_addr_type()` and uses the notifier call chains while adding and deleting addresses. Validator notifiers are invoked before address allocation in blocking contexts.

Other IPv6 code uses the exported well-known addresses for multicast joins, router solicitations, loopback setup, binding logic, routing, and packet construction.

The `__fib6_flush_trees` hook gives non-addrconf components a late-bound way to trigger IPv6 route cache/tree invalidation without requiring full static coupling to the IPv6 module.

`in6_dev_finish_destroy()` is called by `addrconf.c` after `addrconf_ifdown()` or allocation failure has detached a device and marked it dead.

## Risks
Address type classification is security- and policy-sensitive. Incorrect scope bits or handling of mapped, compatible, link-local, loopback, or multicast forms can break bind checks, source address selection, route scope decisions, and userspace address validation.

The distinction between atomic and blocking notifier chains matters. Calling blocking validators from atomic contexts, or registering blocking listeners on the atomic chain, would be unsafe.

`in6_dev_finish_destroy()` assumes higher-level teardown has removed all list and timer references. If callers skip teardown or mishandle reference counts, this function can either leak a live device state or schedule an RCU free while references still exist.

The global `__fib6_flush_trees` pointer is an integration hook. Callers must tolerate it being unset and must treat flushes as expensive.

## Test/Build Signals
Build signals include successful compilation when IPv6 is built-in or modular and successful symbol resolution for address constants, notifier helpers, `__ipv6_addr_type()`, and `in6_dev_finish_destroy()`.

Behavioral tests should classify representative addresses: `::`, `::1`, `ff02::1`, `fe80::1`, `fec0::1`, `fc00::1`, `::ffff:192.0.2.1`, `::192.0.2.1`, and normal global unicast. Device teardown tests should show no warnings from non-empty address lists, multicast lists, pending RS timers, or freeing an alive `inet6_dev`.

