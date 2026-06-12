# Research: sources/linux/net/bridge/br_nf_core.c

## Purpose

`br_nf_core.c` provides the minimal fake route-table support needed by bridge netfilter. Bridged packets are not normally routed, but some IPv4 netfilter paths expect route/destination metadata for operations such as refragmentation and reject handling. This file initializes a bridge-local fake `rtable` and registers fake `dst_ops` so those netfilter consumers can safely query MTU and route flags.

## Important APIs/Data Structures

The exported functions are `br_netfilter_rtable_init()`, `br_nf_core_init()`, and `br_nf_core_fini()`. The central local object is `fake_dst_ops`, a `struct dst_ops` with inert handlers for PMTU update, redirects, copy-on-write metrics, and neighbor lookup, plus `fake_mtu()` returning `dst->dev->mtu`.

`br_netfilter_rtable_init()` initializes `br->fake_rtable`, including the embedded `dst_entry`, `dst.dev`, metrics, `RTAX_MTU`, `DST_NOXFRM`, `DST_FAKE_RTABLE`, and `dst.ops`.

## Control Flow

Module/core initialization calls `br_nf_core_init()`, which delegates to `dst_entries_init(&fake_dst_ops)`. Per bridge setup calls `br_netfilter_rtable_init()` after the bridge netdevice exists. That function initializes the fake route reference count, binds the fake route to the bridge device, installs the bridge metrics array, stores the bridge MTU as route MTU, marks the route as fake/no-transform, and points it at `fake_dst_ops`. Shutdown calls `br_nf_core_fini()`, which destroys the dst entries for the fake ops.

## Dependencies

This file depends on route and destination infrastructure from `<net/route.h>`, IPv4 route types, `struct dst_entry`, and bridge state from `br_private.h`. It is only meaningful when `CONFIG_BRIDGE_NETFILTER` is enabled; otherwise `br_private.h` supplies inline no-op stubs for these APIs. It also includes sysctl conditionally but this file itself does not define sysctl controls.

## Integration Points

The fake route is stored inside `struct net_bridge` under the bridge netfilter configuration block. Bridge netfilter hooks can attach or reference this fake route when adapting bridged skbs to IPv4 netfilter expectations. The fake MTU path integrates with netfilter fragmentation logic; the fake route flags support modules that inspect route state even though no real routing decision occurred.

## Risks

The fake operations intentionally do almost nothing. Any future netfilter consumer that assumes more complete route behavior may require additional fields or callbacks, as the source comment warns. `br_netfilter_rtable_init()` must run after `br->dev` is valid because `fake_mtu()` and the route itself depend on the netdevice. Incorrect metrics initialization could produce wrong MTU behavior during refragmentation.

## Test/Build Signals

Build coverage should include bridge netfilter enabled and disabled. Runtime signals include enabling bridge netfilter sysctls/options and exercising bridged IPv4 traffic through iptables/nftables rules that trigger rejection or fragmentation paths. Useful failure signals are warnings or crashes in dst/route code, incorrect MTU handling, and bridge netfilter tests that pass without a real route attached.

