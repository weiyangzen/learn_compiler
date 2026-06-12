# Research: sources/linux/crypto/crypto_user.c

## Purpose
`crypto_user.c` exposes the Linux kernel crypto algorithm registry over `NETLINK_CRYPTO`. It lets privileged userspace enumerate algorithms, request a single algorithm report, adjust instance priority, trigger lazy module lookup, delete template-built instances, and delete the default RNG.

## Important APIs and Data Structures
`struct crypto_dump_info` carries the input skb, output skb, sequence number, and netlink flags while building multipart replies.

`crypto_alg_match()` walks `crypto_alg_list` under `crypto_alg_sem`, filters by type/mask/name, and pins the chosen `struct crypto_alg` with `crypto_mod_get()`.

Reporting is split across `crypto_report_cipher()`, `crypto_report_one()`, `crypto_report_alg()`, `crypto_report()`, and `crypto_dump_report()`. The file knows about generic `crypto_alg` metadata and delegates type-specific reporting to `alg->cra_type->report()` when present.

Mutation entry points are `crypto_update_alg()`, `crypto_del_alg()`, `crypto_add_alg()`, and `crypto_del_rng()`.

Dispatch is table-driven through `crypto_dispatch[]`, keyed by `CRYPTO_MSG_*`.

## Control Flow
Per-network-namespace init (`crypto_netlink_init()`) creates a `NETLINK_CRYPTO` socket and installs `crypto_netlink_rcv()` as the receive callback. Incoming skbs are serialized with `crypto_cfg_mutex` and passed to `netlink_rcv_skb()`, which calls `crypto_user_rcv_msg()` for each message.

`crypto_user_rcv_msg()` validates the message type, handles the `NLM_F_DUMP` special case for `CRYPTO_MSG_GETALG`, parses attributes with `nlmsg_parse_deprecated()`, then dispatches to the corresponding `.doit` handler.

Single-algorithm reporting uses `crypto_report()`: validate names, find the algorithm, allocate a reply skb, populate a netlink message with `crypto_report_alg()`, then `nlmsg_unicast()` the result back to the sender.

Dump reporting uses `crypto_dump_report()`: resume from `cb->args[0]`, iterate `crypto_alg_list`, append one report per algorithm until the skb fills, and store the iteration position for the next dump callback.

Mutation handlers are intentionally narrow. `crypto_update_alg()` can only change priority and first removes spawns from the algorithm under the write lock. `crypto_del_alg()` only permits unregistering template instances with low reference counts. `crypto_add_alg()` is not a constructor; it forces module lookup/instantiation by name and optionally adjusts priority afterward.

## Dependencies
The file depends on the kernel crypto core registry (`crypto_alg_list`, `crypto_alg_sem`, `crypto_alg_mod_lookup()`, `crypto_unregister_instance()`), netlink helpers, network namespaces, capability checks, and type-specific crypto internals such as skcipher, RNG, akcipher, and KPP reporting.

`internal.h` is used for internal crypto-core declarations such as `CRYPTO_REPORT_MAXSIZE` and helper routines not exported to external modules.

## Integration Points
This file is the userspace control plane for registered crypto algorithms. Any algorithm that correctly populates `struct crypto_alg`, and optionally `cra_type->report()`, becomes visible through these netlink operations.

Because sockets are per-netns, each network namespace gets its own `crypto_nlsk`. Consumers in tools like `iproute2`, custom admin utilities, or test harnesses can enumerate algorithms without direct sysfs parsing.

The delete path explicitly integrates with template instances: core algorithms such as `aes` are not removable here, but instances created from templates are.

## Risks
The interface is lock-sensitive: it mixes `crypto_cfg_mutex`, `crypto_alg_sem`, module references, and netlink dump state. Future changes need to preserve lock ordering and reference lifetimes carefully.

Deletion and update semantics are intentionally restrictive. Relaxing the `CRYPTO_ALG_INSTANCE` or reference-count checks would risk orphaning live algorithms from `crypto_alg_list`.

`crypto_report_one()` falls back to a small built-in type switch when `cra_type->report()` is absent, so new algorithm types need explicit report support or userspace visibility will be partial.

`crypto_reportstat()` is stubbed to `-ENOTSUPP`, so callers expecting statistics from the old API get no data.

## Test/Build Signals
Build-time signals are the `module_init(crypto_user_init)` and `module_exit(crypto_user_exit)` hooks plus the `MODULE_ALIAS("net-pf-16-proto-21")` netlink alias.

Runtime validation is mostly structural: capability checks (`CAP_NET_ADMIN`), strict minimum message sizes in `crypto_msg_min[]`, NLA policy for priority, and multipart dump sizing based on `CRYPTO_REPORT_MAXSIZE`.

There are no selftests in this file; confidence comes from successful module load, netns socket creation, and correct behavior of `GETALG` dump/report requests against the live crypto registry.
