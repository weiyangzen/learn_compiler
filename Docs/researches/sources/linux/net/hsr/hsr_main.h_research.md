# Research: sources/linux/net/hsr/hsr_main.h

## Purpose

`hsr_main.h` is the private shared header for the Linux HSR and PRP implementation. It centralizes protocol timing constants, wire-format structures, tag/RCT helpers, port/private state, protocol operation callbacks, RCU iteration helpers, debugfs stubs, and small frame-inspection helpers used by HSR/PRP device, forwarding, frame registry, slave, and netlink code.

## Important APIs and Data Structures

- Timing and sequence constants include `HSR_LIFE_CHECK_INTERVAL`, `HSR_NODE_FORGET_TIME`, `HSR_ENTRY_FORGET_TIME`, `PRUNE_PERIOD`, `HSR_SEQNR_START`, and `HSR_SUP_SEQNR_START`.
- Wire structures include `hsr_ethhdr`, `hsr_vlan_ethhdr`, `hsr_sup_tag`, `hsr_sup_payload`, `hsrv0_ethhdr_sp`, `hsrv1_ethhdr_sp`, and `prp_rct`.
- Tag helpers include `set_hsr_tag_path()`, `set_hsr_tag_LSDU_size()`, `set_hsr_stag_path()`, `set_hsr_stag_HSR_ver()`, `get_prp_LSDU_size()`, `set_prp_lan_id()`, and `set_prp_LSDU_size()`.
- Core state is carried by `struct hsr_port`, `struct hsr_proto_ops`, `struct hsr_self_node`, and `struct hsr_priv`.
- Packet helpers include `hsr_get_skb_sequence_nr()`, `skb_get_PRP_rct()`, `prp_get_skb_sequence_nr()`, and `prp_check_lsdu_size()`.

## Control Flow

The header does not drive execution directly; it defines the common contracts used by HSR/PRP modules. Packet paths read or write HSR tags and PRP RCTs through inline helpers, while the forwarding path dispatches protocol-specific behavior through `hsr_priv::proto_ops`. Port walkers use RCU list iteration macros over `hsr_priv::ports`, and debugfs calls compile to real functions or no-op stubs depending on `CONFIG_DEBUG_FS`.

## Dependencies

It depends on Linux netdevice, list, VLAN, Ethernet, byte-order, skb, RCU, timers, spinlocks, debugfs, and UAPI HSR definitions from `linux/if_hsr.h`. It references HSR/PRP concepts implemented by other HSR files, including frame information, node registry, forwarding, and device lifecycle.

## Integration Points

`hsr_slave.c` uses `hsr_port`, `hsr_priv`, and protocol ingress helpers for receive handling. `hsr_netlink.c` reads `hsr_priv` and port lists for link reporting. Forwarding and frame registry code supply the `hsr_proto_ops` implementations and sequence/node behavior behind this header's declarations.

## Risks

The bit packing in HSR tag and PRP LAN/LSDU fields is protocol-sensitive and relies on correct endian conversion. `skb_get_PRP_rct()` assumes sufficient tailroom and that callers validate frame shape before treating the skb tail as an RCT. RCU list access requires callers to hold the documented RCU or RTNL protection. `prp_check_lsdu_size()` must keep VLAN and supervision-frame size rules aligned with PRP wire format.

## Test and Build Signals

Build signals include successful compilation with and without `CONFIG_DEBUG_FS` and across HSR/PRP protocol variants. Runtime signals include correct HSR sequence extraction, PRP suffix recognition, LSDU-size validation for VLAN and non-VLAN frames, stable RCU port iteration under link changes, and no unaligned-access warnings from supervision multicast address comparisons.
