# Research: sources/linux/net/dsa/tag.h

## Purpose
This header defines DSA tag-driver registration helpers and inline packet/tag utility routines used by taggers and the DSA receive/transmit paths.

## Important APIs and Data Structures
`struct dsa_tag_driver` binds `const struct dsa_device_ops *ops` to list linkage and a module owner. The header declares tag-driver lookup/put functions, `dsa_pack_type`, `dsa_tag_protocol_to_str()`, and registration functions. Macros such as `MODULE_ALIAS_DSA_TAG_DRIVER`, `module_dsa_tag_driver()`, and `module_dsa_tag_drivers()` generate module init/exit and aliases for tagger modules.

Inline helpers compute tag overhead, find a user netdev from conduit/switch/port IDs, perform software VLAN untagging, identify designated bridge ports by VID, set default offload forwarding marks, move Ethernet headers around DSA tags, locate EtherType tag positions, and compute HSR-aware transmit port masks.

## Control Flow
The module macros create static `struct dsa_tag_driver` objects and init/exit functions that register or unregister them. Inline receive helpers are called from `tag.c` and individual taggers to normalize VLAN tag handling, bridge forwarding marks, and DSA header placement.

## Dependencies
The header depends on VLAN, list, DSA, port, user, bridge VLAN, skb, and module infrastructure. Some helpers assume RCU or packet-path context from their callers.

## Integration Points
Tagger source files use the registration macros and header manipulation helpers. `conduit.c` uses `dsa_tag_protocol_overhead()` and tagger string conversion. `tag.c` uses the receive-path helpers. DSA HSR offload helpers rely on `dsa_xmit_port_mask()`.

## Risks
Several helpers encode packet layout assumptions: callers must push/pull the right lengths before `dsa_strip_etype_header()` or `dsa_alloc_etype_header()`. The VLAN-unaware bridge untag helper documents a known FIXME around private VID assumptions. Module alias correctness is required for automatic tagger loading by protocol ID or name.

## Test and Build Signals
Build signals include successful compilation of tagger modules using the macros. Runtime signals include tagger autoload aliases, correct software VLAN untagging for bridge PVID cases, correct header manipulation in tagger packet paths, and HSR duplicate transmit masks when HSR offload is active.
