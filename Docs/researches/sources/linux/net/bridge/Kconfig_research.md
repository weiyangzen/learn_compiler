# Research: sources/linux/net/bridge/Kconfig

## Purpose
`Kconfig` defines user-visible kernel configuration options for the Linux Ethernet bridge and its optional bridge features: multicast snooping, VLAN filtering, Media Redundancy Protocol, and Connectivity Fault Management.

## Important APIs and Data Structures
The configuration symbols are `BRIDGE`, `BRIDGE_IGMP_SNOOPING`, `BRIDGE_VLAN_FILTERING`, `BRIDGE_MRP`, and `BRIDGE_CFM`. `BRIDGE` is a tristate and selects `LLC` and `STP`. The optional features are booleans that depend on `BRIDGE`, with additional dependencies for `BRIDGE_IGMP_SNOOPING` on `INET` and `BRIDGE_VLAN_FILTERING` on `VLAN_8021Q`.

## Control Flow
Kconfig resolution starts with `BRIDGE`. If it is disabled, none of the bridge feature booleans are available. If enabled, defaults select multicast snooping as `y`, VLAN filtering and MRP as `n`, and CFM remains opt-in without an explicit default.

The selected values feed Kbuild conditionals in the bridge Makefile and preprocessor conditionals throughout bridge code.

## Dependencies
The base bridge requires LLC and STP support. IGMP/MLD snooping needs IP networking. VLAN filtering needs 802.1Q VLAN support. MRP and CFM depend only on the bridge core in this file, though their implementation has runtime dependencies on bridge netlink and frame handling.

## Integration Points
The symbols drive object inclusion in `sources/linux/net/bridge/Makefile`, feature-specific netlink exposure, and compile-time stubs in `br_private.h`. User-space sees the resulting capabilities through bridge netlink operations and available kernel module support.

## Risks
Configuration changes alter bridge feature availability and binary size. Enabling bridge netfilter is mentioned in help text but defined elsewhere, so users can confuse bridge packet forwarding with IP firewall visibility. Defaults also matter: multicast snooping is enabled by default, while VLAN filtering and resilience/OAM features are not.

## Test and Build Signals
Build tests should cover `BRIDGE=n`, built-in, and module builds, plus optional combinations for snooping, VLAN filtering, MRP, and CFM. Runtime smoke tests should verify that disabled features do not expose unusable netlink knobs and enabled features link their objects successfully.
