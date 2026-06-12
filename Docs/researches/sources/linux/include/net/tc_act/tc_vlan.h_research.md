# Research: sources/linux/include/net/tc_act/tc_vlan.h

## Purpose
Defines private state and accessors for the TC VLAN action, which pushes, pops, modifies, or pushes Ethernet VLAN headers.

## Important APIs/data structures
`struct tcf_vlan_params` stores action result, VLAN action type, push destination/source MAC addresses, VLAN ID, protocol, priority, priority-present flag, and RCU lifetime. `struct tcf_vlan` embeds `struct tc_action`. Accessors return action, push VID, push protocol, push priority, and copy push Ethernet addresses.

## Control flow
Configuration installs VLAN parameters under RCU. Execution performs the requested VLAN operation using those values. Dump/offload paths read parameters through inline accessors under RCU.

## Dependencies
Depends on generic TC action APIs, UAPI VLAN action definitions, Ethernet address constants, RCU, and packet VLAN manipulation helpers outside this header.

## Integration points
Used in TC pipelines for VLAN tag manipulation and by switch/NIC offload translation.

## Risks
Priority presence and value must be distinguished correctly. Push source/destination copies must use valid buffers. RCU reads require valid action lifetime and synchronized parameter replacement.

## Test/build signals
Build coverage comes from `CONFIG_NET_ACT_VLAN`. Runtime signals include VLAN push/pop/modify tests, Ethernet push behavior, priority handling, and hardware offload dumps.
