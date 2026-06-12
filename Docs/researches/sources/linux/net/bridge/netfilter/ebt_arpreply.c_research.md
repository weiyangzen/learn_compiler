# Research: sources/linux/net/bridge/netfilter/ebt_arpreply.c

## Purpose
This file implements the legacy ebtables `arpreply` target for the `nat` table. It replies to ARP requests with a configured MAC address and then returns the configured ebtables verdict.

## Important APIs/data structures
The module registers `struct xt_target ebt_arpreply_tg_reg` with target data `struct ebt_arpreply_info`. The target function `ebt_arpreply_tg()` reads ARP fields and calls `arp_send()` to generate a reply.

## Control flow
During rule evaluation, the target safely reads the ARP header, verifies the packet is an Ethernet/IPv4 ARP request, reads sender hardware address, sender IP, and destination IP, sends an ARP reply on the input device with the configured MAC, and returns `info->target`. The check function enforces ARP EtherType, valid ebtables target verdict, and rejects `EBT_RETURN` from base chains.

## Dependencies
It depends on xtables, bridge ebtables, ARP helpers, Ethernet constants, and UAPI `ebt_arpreply.h`.

## Integration points
It is built by `CONFIG_BRIDGE_EBT_ARPREPLY`, restricted to the legacy ebtables `nat` table and bridge prerouting-style usage, and is dispatched through the ebtables target mechanism.

## Risks
Malformed ARP packets are dropped if required fields cannot be read. Incorrect target validation could permit invalid verdicts or base-chain returns. The generated reply uses `xt_in(par)`, so hook/device context must be valid for intended use.

## Test/build signals
Build with `CONFIG_BRIDGE_EBT_ARPREPLY` and INET support. Runtime checks should add nat table ARP reply rules, verify replies for valid requests, verify no reply for non-request or non-Ethernet/IPv4 ARP, and test invalid target verdict rejection.
