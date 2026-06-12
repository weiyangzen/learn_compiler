# Research: sources/linux/include/uapi/linux/netdev.h

## Purpose
This header defines the generic-netlink netdev family ABI for XDP features, queue/NAPI data, page-pool stats, queue statistics, and interface metadata. The leading source comment describes: Do not edit directly, auto-generated from:.

## Important APIs/Data Structures
Named enums include `netdev_xdp_act`, `netdev_xdp_rx_metadata`, `netdev_xsk_flags`, `netdev_queue_type`, `netdev_qstats_scope`, `netdev_napi_threaded`. Netlink/family identifiers include `NETDEV_FAMILY_NAME` "netdev". The header exports 4 object-like macros and 0 function-like helper macros; dominant macro families are `NETDEV_FAMILY` (2), `NETDEV_MCGRP` (2). Representative macros: `NETDEV_FAMILY_NAME` = `"netdev"`, `NETDEV_FAMILY_VERSION` = `1`, `NETDEV_MCGRP_MGMT` = `"mgmt"`, `NETDEV_MCGRP_PAGE_POOL` = `"page-pool"`.

## Control Flow
There is no local executable control flow. Runtime behavior is driven by user space selecting commands, attributes, flags, states, or verdicts from this header and serializing them into socket options, rtnetlink, generic-netlink, or netfilter messages handled elsewhere.

## Dependencies
It has no explicit include dependencies beyond its include guard. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include rtnetlink, generic netlink, socket options, networking tools, and kernel protocol modules that serialize these attributes across the user/kernel ABI. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Netlink enum numbering is append-only in practice; changing attribute IDs, policy expectations, or multicast group names can break iproute2 and other tools. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include networking selftests or tool builds that exercise these constants through netlink/socket APIs, plus kernel builds of the matching protocol module. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/netdev.h_research.md`; no checklist state is modified.
