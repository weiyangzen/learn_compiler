# Research: sources/linux/include/uapi/linux/gtp.h

## Purpose
This header defines the Generic Netlink ABI for the Linux GTP tunnel driver. It names the multicast group and provides command, version, and attribute identifiers for managing GTP tunnels and PDP contexts.

## Important APIs and Data Structures
`GTP_GENL_MCGRP_NAME` names the multicast group. `enum gtp_genl_cmds` includes add, delete, get, and dump style commands. `enum gtp_version` distinguishes GTPv0 and GTPv1. `enum gtp_attrs` includes link, version, TID, peer address, MS address, flow, net namespace fd, and I-TID attributes, with `GTPA_MAX` marking the parse limit.

## Control Flow
User space discovers the GTP generic netlink family, then sends tunnel-management commands with the relevant `GTPA_*` attributes. The kernel uses the same attributes in replies and dumps.

## Dependencies
This header is self-contained and relies on Generic Netlink definitions from including contexts rather than including them directly.

## Integration Points
It integrates with the GTP kernel module and user tools that provision mobile packet-core tunnel state through netlink.

## Risks
GTP version, TEID/TID, peer, and MS address attributes must be consistent. The legacy alias `GTPA_SGSN_ADDRESS` maps to peer address, so new code should avoid relying on old naming where clarity matters.

## Test and Build Signals
Build signals include netlink tool compilation. Runtime signals include successful family discovery, add/delete of PDP contexts, dumps showing expected TEIDs and addresses, and packet forwarding through configured GTP tunnels.
