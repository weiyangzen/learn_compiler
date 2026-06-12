# Research: sources/linux/drivers/net/ethernet/microchip/vcap/vcap_tc.c

## Purpose
This file translates Linux traffic-control flower dissector matches into Microchip VCAP rule keys. Each handler consumes one flow dissector key class, writes matching fields into a `struct vcap_rule`, and records the dissector key as used.

## Important APIs/data structures
The central input is `struct vcap_tc_flower_parse_usage`, which carries the `flow_cls_offload`, `flow_rule`, destination `vcap_rule`, protocol context, VLAN TPID state, and `used_keys` bitmap. Handler APIs include `vcap_tc_flower_handler_ethaddr_usage`, IPv4/IPv6 address handlers, port, CVLAN, VLAN, TCP flags, ARP, and IP TOS handlers.

The file uses kernel flow dissector helpers such as `flow_rule_match_eth_addrs`, `flow_rule_match_ipv4_addrs`, `flow_rule_match_ports`, `flow_rule_match_vlan`, `flow_rule_match_tcp`, `flow_rule_match_arp`, and `flow_rule_match_ip`. It writes VCAP keys with `vcap_rule_add_key_u32`, `vcap_rule_add_key_u48`, `vcap_rule_add_key_u128`, and `vcap_rule_add_key_bit`. ARP opcode translation is represented by local `enum vcap_is2_arp_opcode` and `enum vcap_arp_opcode`.

## Control flow
Each handler follows the same pattern: read the relevant flower match, skip fields with zero masks, convert network byte order where needed, add one or more VCAP keys, set `st->used_keys`, and return zero. On a VCAP add failure or unsupported ARP hardware-address mask, the handler sets an extack message through `NL_SET_ERR_MSG_MOD()` and returns the error.

Protocol-specific handlers gate work on `st->l3_proto`: IPv4 address keys are only emitted for `ETH_P_IP`, IPv6 keys only for `ETH_P_IPV6`, and ARP/RARP opcodes are mapped differently based on the layer-3 protocol. The VLAN handler can store `st->tpid` when a VLAN TPID mask is present; the CVLAN handler chooses VID/PCP key fields based on the tag protocol ID.

## Dependencies
The file depends on networking headers for flow offload, IPv6 helpers, TCP flag constants, and Ethernet protocol constants. It depends on the local VCAP client API for rule mutation and VCAP field IDs. It also depends on the caller to populate `l3_proto`, `l4_proto`, `vrule`, `frule`, and extack-capable offload context correctly.

## Integration points
All handler functions are exported with `EXPORT_SYMBOL_GPL`, allowing Microchip Ethernet drivers and VCAP TC integration code to compose them into a larger flower parser. The handlers integrate with the VCAP rule builder by adding `VCAP_KF_*` keys, and with tc flower diagnostics by reporting parse failures through netlink extack.

## Risks
Unsupported match shapes can surface as parse failures after partial key insertion; callers need to discard or roll back the rule on error. ARP hardware address matching is explicitly unsupported by the IS2 ARP keyset and returns `-EINVAL`. Byte-order conversion is critical for IPv4, port, and ARP IP fields. VLAN key selection depends on TPID interpretation, so incorrect TPID context can produce keys in the wrong VCAP fields.

## Test/build signals
Successful build requires all exported handlers to match the declarations in `vcap_tc.h` and VCAP API key enums. Functional signals come from tc flower offload tests or driver tests that install rules for Ethernet addresses, IPv4/IPv6 addresses, ports, VLAN/CVLAN, TCP flags, ARP, and IP TOS and verify that expected VCAP keys and extack errors are produced.
