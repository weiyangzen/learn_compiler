# Research: sources/linux/include/net/tc_act/tc_ife.h

## Purpose
Declares private state and metadata operation hooks for the TC IFE action, which encapsulates packets with Inter-FE metadata.

## Important APIs/data structures
`struct tcf_ife_params` stores Ethernet destination/source/type, flags, metadata list, and RCU lifetime. `struct tcf_ife_info` embeds `struct tc_action`. `struct tcf_meta_info` stores a metadata operation, value, ID, and list node. `struct tcf_meta_ops` defines metadata presence, encode/decode/get/alloc/release/validate callbacks plus module ownership. Helper APIs cover u32/u16 metadata allocation, validation, encoding, release, and `register_ife_op()` / `unregister_ife_op()`.

## Control flow
IFE action configuration installs Ethernet wrapper parameters and a list of metadata entries. Metadata modules register `tcf_meta_ops`; execution encodes or decodes metadata by invoking those callbacks.

## Dependencies
Depends on TC action APIs, Ethernet helpers, rtnetlink, list handling, skb metadata, and module ownership.

## Integration points
Used by `act_ife` and IFE metadata modules. Integrates TC pipelines with metadata transport across interfaces or nodes.

## Risks
Metadata callback ownership and list lifetime must be safe across module unload and action replacement. Encoders and validators must agree on netlink attribute lengths and metadata IDs. Ethernet header fields must be copied consistently.

## Test/build signals
Build coverage comes from `CONFIG_NET_ACT_IFE` and IFE metadata modules. Runtime signals include metadata registration, encode/decode round trips, netlink validation failures, and action cleanup.
