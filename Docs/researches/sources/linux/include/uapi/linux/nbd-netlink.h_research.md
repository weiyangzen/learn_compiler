# Research: sources/linux/include/uapi/linux/nbd-netlink.h

## Purpose
This header defines the generic-netlink control-plane ABI for Network Block Device connection, backend, runtime, and status attributes. The leading source comment describes: This program is free software; you can redistribute it and/or modify it under the terms of the GNU General Public License v2 as published by the Free Software Foundation. This program is distributed in the hope that it will be useful, but W.

## Important APIs/Data Structures
Anonymous enum constants include `NBD_ATTR_UNSPEC`, `NBD_ATTR_INDEX`, `NBD_ATTR_SIZE_BYTES`, `NBD_ATTR_BLOCK_SIZE_BYTES`, `NBD_ATTR_TIMEOUT`, `NBD_ATTR_SERVER_FLAGS`, `NBD_ATTR_CLIENT_FLAGS`, `NBD_ATTR_SOCKETS`, `NBD_ATTR_DEAD_CONN_TIMEOUT`, `NBD_ATTR_DEVICE_LIST`, `NBD_ATTR_BACKEND_IDENTIFIER`, `NBD_DEVICE_ITEM_UNSPEC`, plus 14 more. Netlink/family identifiers include `NBD_GENL_FAMILY_NAME` "nbd", `NBD_GENL_MCAST_GROUP_NAME` "nbd_mc_group". The header exports 9 object-like macros and 0 function-like helper macros; dominant macro families are `NBD_GENL` (3), `NBD_DEVICE` (2), `NBD_SOCK` (2), `NBD_ATTR` (1), `NBD_CMD` (1). Representative macros: `NBD_GENL_FAMILY_NAME` = `"nbd"`, `NBD_GENL_VERSION` = `0x1`, `NBD_GENL_MCAST_GROUP_NAME` = `"nbd_mc_group"`, `NBD_ATTR_MAX` = `(__NBD_ATTR_MAX - 1)`, `NBD_DEVICE_ITEM_MAX` = `(__NBD_DEVICE_ITEM_MAX - 1)`, `NBD_DEVICE_ATTR_MAX` = `(__NBD_DEVICE_MAX - 1)`, `NBD_SOCK_ITEM_MAX` = `(__NBD_SOCK_ITEM_MAX - 1)`, `NBD_SOCK_MAX` = `(__NBD_SOCK_MAX - 1)`, `NBD_CMD_MAX` = `(__NBD_CMD_MAX - 1)`.

## Control Flow
There is no local executable control flow. Runtime behavior is driven by user space selecting commands, attributes, flags, states, or verdicts from this header and serializing them into socket options, rtnetlink, generic-netlink, or netfilter messages handled elsewhere.

## Dependencies
It has no explicit include dependencies beyond its include guard. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include rtnetlink, generic netlink, socket options, networking tools, and kernel protocol modules that serialize these attributes across the user/kernel ABI. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Netlink enum numbering is append-only in practice; changing attribute IDs, policy expectations, or multicast group names can break iproute2 and other tools. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include networking selftests or tool builds that exercise these constants through netlink/socket APIs, plus kernel builds of the matching protocol module. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/nbd-netlink.h_research.md`; no checklist state is modified.
