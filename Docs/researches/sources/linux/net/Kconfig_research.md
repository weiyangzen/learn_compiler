# Research: sources/linux/net/Kconfig

## Purpose
`net/Kconfig` is the top-level networking configuration menu. It gates the entire networking stack behind `NET`, includes protocol/subsystem Kconfig files, and defines common networking feature flags and test/debug options.

## Important APIs and Data Structures
The important units are Kconfig symbols. `NET` is a `menuconfig` that selects core attribute and BPF support. Common internal feature symbols include `NET_INGRESS`, `NET_EGRESS`, `NET_XGRESS`, `SKB_EXTENSIONS`, `NET_CRC32C`, `PAGE_POOL`, `NET_DEVLINK`, and `NET_SOCK_MSG`.

User-visible feature symbols include `INET`, `NETFILTER`, `BRIDGE_NETFILTER`, `PCPU_DEV_REFCNT`, `MAX_SKB_FRAGS`, `RPS`, `XPS`, cgroup socket classifiers, `BQL`, `BPF_STREAM_PARSER`, `NET_PKTGEN`, `NET_DROP_MONITOR`, `WIRELESS`, `LWTUNNEL`, `ETHTOOL_NETLINK`, and KUnit test entries.

## Control Flow
Kconfig control flow is conditional inclusion. If `NET` is disabled, this subtree is skipped. If `INET` is enabled, IPv4/IPv6/netlabel/MPTCP menus are sourced. If `NETFILTER` is enabled, advanced netfilter and per-family Kconfig files are sourced. Other protocol files, including ATM, AppleTalk, 9P, wireless, and many L2/L3 subsystems, are sourced in fixed order.

## Dependencies
The file depends on global Kconfig symbols such as `COMPAT`, `SMP`, `SYSFS`, `CGROUPS`, `DEBUG_KERNEL`, `KUNIT`, `TRACEPOINTS`, `PHYLIB`, and architecture filters like `!S390` for wireless.

## Integration Points
Symbols defined here are consumed by `net/Makefile` and subsystem Makefiles. The file explicitly sources `net/atm/Kconfig`, `net/appletalk/Kconfig`, and `net/9p/Kconfig`, linking this work item's protocol transports and legacy protocols into the broader networking build.

## Risks
Because this file centralizes broad networking defaults, dependency mistakes can expose code without required infrastructure or hide expected options. Source ordering matters where subsystems assume earlier menus or symbols. Some options default to enabled under broad conditions, so changes can have large build and runtime impact.

## Test and Build Signals
Build signals are Kconfig resolution and allmodconfig/allyesconfig coverage. Useful checks include confirming `CONFIG_ATALK` reaches `net/appletalk`, `CONFIG_ATM` reaches `net/atm`, `CONFIG_NET_9P` reaches `net/9p`, and KUnit options only appear with `CONFIG_KUNIT`.
