# Research: sources/linux/drivers/net/dsa/bcm_sf2_cfp.c

## Purpose
`bcm_sf2_cfp.c` implements Broadcom SF2 Content Flow Processor support for ethtool RX network flow classification. It converts supported TCP/UDP IPv4 and IPv6 flow specs into CFP UDF layouts, TCAM entries, action/policer RAM entries, and statistics, while maintaining a software list of installed rules for lookup, delete, resume, and ethtool reporting.

## Important APIs and data structures
- `struct cfp_rule` stores the DSA port, original `ethtool_rx_flow_spec`, and list link for software rule tracking.
- `struct cfp_udf_slice_layout` and `struct cfp_udf_layout` describe how hardware UDF slices extract packet fields.
- `udf_tcpip4_layout` and `udf_tcpip6_layout` define the supported TCP/UDP IPv4 and IPv6 field extraction layouts.
- Public functions are `bcm_sf2_get_rxnfc()`, `bcm_sf2_set_rxnfc()`, `bcm_sf2_cfp_rst()`, `bcm_sf2_cfp_exit()`, `bcm_sf2_cfp_resume()`, and the CFP ethtool stats helpers.
- Internal operations include `bcm_sf2_cfp_op()`, `bcm_sf2_cfp_rule_addr_set()`, IPv4/IPv6 rule setters, rule comparison/find/delete helpers, and action/policer setup.

## Control flow
Insertion enters through `bcm_sf2_set_rxnfc()` with `ETHTOOL_SRXCLSRLINS`, takes `priv->cfp.lock`, validates unsupported extensions and locations, rejects duplicates, allocates a software rule, and delegates to `bcm_sf2_cfp_rule_insert()`. The insert path maps a ring cookie to destination port/queue, optionally programs VLAN membership through DSA VLAN ops, accounts for the SF2 port 6 destination-map hole, and selects IPv4 or IPv6 programming.

IPv4 rules use one UDF slice: program the UDF layout, write source port map and IP/protocol/mask metadata, pack IPv4 addresses, L4 ports, VLAN TCI, and slice-valid fields into CFP data/mask registers, write TCAM, write action/policer RAM, enable CFP for the ingress port, and set `used`/`unique` bits. IPv6 rules use two chained TCAM entries: one for source address/source port and one for destination address/destination port, with the second exposed as the ethtool location and the first recorded as a non-unique companion rule.

Deletion validates that the requested location is unique and nonzero, finds the software rule, reads the TCAM entry, extracts any chained companion location, clears valid bits, writes the entry back, clears bitmaps, and removes the software list node. Resume disables CFP, resets TCAM, removes stale programmed entries, and reinserts each software rule.

## Dependencies
This file depends on Linux ethtool flow specs, flow dissector/offload helpers, DSA, switchdev VLAN objects, bridge VLAN flags, list/bitmap APIs, and the SF2 register helpers/macros from `bcm_sf2.h` and `bcm_sf2_regs.h`.

## Integration points
- Called by `bcm_sf2.c` through DSA ethtool RXNFC hooks.
- Uses DSA port and CPU-port metadata to interpret `ring_cookie` destinations and WoL flow destinations.
- Uses DSA VLAN add/delete operations when a classifier rule includes VLAN matching and egress tagging behavior.
- Appends CFP counter strings and data after B53 ethtool statistics.
- Resume/exit are called by SF2 core lifecycle paths to restore or remove TCAM state.

## Risks
- The visible snapshot contains `return 0; return 0;`, duplicated `if (!rule)`, and use of nonstandard-looking `kzalloc_obj(*rule)`, which are build or style risks depending on local helper definitions.
- In `bcm_sf2_cfp_ipv4_rule_set()`, the created `flow` is not destroyed on success, suggesting a leak unless ownership is hidden by a local API contract.
- IPv6 mask programming for the destination port passes `ports.key->dst` where a mask value appears intended, which can make destination-port masks too specific or wrong.
- Rule insertion can program VLAN membership before later TCAM programming fails; rollback appears incomplete for VLAN side effects.
- Rule bitmaps and software list must remain synchronized across partial IPv6 insert/delete failures and resume reprogramming.
- Hardware rule 0 is reserved; all bitmap and count operations must preserve that invariant.

## Test/build signals
Compile signals should cover ethtool RXNFC, flow dissector, switchdev, and DSA APIs. This snapshot should be expected to expose the suspicious allocator and duplicated statements during build/static analysis. Runtime validation should include inserting/deleting IPv4 and IPv6 TCP/UDP rules, explicit and automatic locations, duplicate rejection, VLAN-extended rules, WoL rules targeting the CPU port, ethtool rule dump/get/count, CFP counter reads, suspend/resume rule restoration, and error-path tests for full TCAM and unsupported flow types.
