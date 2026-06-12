# Research: sources/linux/drivers/net/ethernet/microchip/vcap/vcap_tc.h

## Purpose
This header defines the shared parse-state structure and public handler prototypes for Microchip VCAP tc flower parsing.

## Important APIs/data structures
`struct vcap_tc_flower_parse_usage` is the central data structure. It carries the tc offload object, flow rule, target VCAP rule, VCAP admin pointer, layer-3 and layer-4 protocol context, current VLAN TPID, and a bitmap of flow dissector keys consumed by handlers.

The declared APIs are the flower usage handlers for Ethernet addresses, IPv4, IPv6, port numbers, customer VLAN, VLAN, TCP flags, ARP, and IP TOS. The VLAN handler takes caller-selected VCAP VID and PCP key fields so it can be reused for different tag positions.

## Control flow
The header has no executable control flow. It defines the data contract used by parser code that calls one or more handlers in sequence and inspects `used_keys` afterward.

## Dependencies
The structure uses `struct flow_cls_offload`, `struct flow_rule`, `struct vcap_rule`, `struct vcap_admin`, and `enum vcap_key_field`, so consumers need the appropriate networking and VCAP API declarations in scope. The implementation in `vcap_tc.c` depends on this header for consistent prototypes.

## Integration points
This header is the integration surface between VCAP-aware Ethernet drivers and the generic helper implementation in `vcap_tc.c`. Driver parser code can include it, initialize a `vcap_tc_flower_parse_usage`, then call selected handlers according to flower dissector usage.

## Risks
The header does not include all type definitions it references, so include ordering can break compilation if a consumer does not include the required flow/VCAP headers first. The `used_keys` field is an `unsigned long long`; callers must ensure dissector key IDs fit the bitmap usage pattern in the implementation.

## Test/build signals
Build success confirms prototype agreement with `vcap_tc.c` and any driver users. Runtime or unit tests should verify that callers can chain handlers and that `used_keys`, `tpid`, and VCAP rule contents are updated consistently.
