# Research: sources/linux/net/bridge/netfilter/ebtable_broute.c

## Purpose
This file implements the legacy ebtables `broute` table, which decides whether ingress bridge-port frames should be bridged or routed.

## Important APIs/data structures
The file defines initial `BROUTING` chain state through `struct ebt_entries`, `struct ebt_replace_kernel`, and `struct ebt_table`. It registers one `struct nf_hook_ops` at `NF_BR_PRE_ROUTING` with priority `NF_BR_PRI_FIRST`. The hook function is `ebt_broute()`.

## Control flow
At module initialization, per-net operations are registered and the broute table template is registered. When a table is instantiated for a net namespace, `ebt_register_table()` installs the hook. Runtime checks the ingress bridge port and forwarding state, runs `ebt_do_table()` at the brouting hook, and maps an ebtables `DROP` verdict into netfilter `ACCEPT` plus `BR_INPUT_SKB_CB(skb)->br_netfilter_broute = 1`, meaning the frame should be routed rather than bridged.

## Dependencies
It depends on legacy ebtables core APIs, bridge private state, bridge input skb control block, netfilter bridge hook constants, and per-net registration.

## Integration points
It is built by `CONFIG_BRIDGE_EBT_BROUTE`, depends on legacy ebtables support, and is referenced by bridge input processing before ordinary ebtables tables. DNAT and redirect targets can also be valid in the broute table.

## Risks
The inverted meaning of `DROP` is compatibility-sensitive and easy to misinterpret. The hook repairs `PACKET_HOST` classification when bridge input previously treated the logical bridge MAC as local. Per-net pre-exit must unregister hooks before freeing the table.

## Test/build signals
Build with `CONFIG_BRIDGE_EBT_BROUTE` and legacy ebtables core. Runtime checks should add broute rules returning accept/drop, verify bridge-vs-route behavior, validate `br_netfilter_broute`, test packet type repair, and remove namespaces/modules cleanly.
