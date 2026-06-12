# Research: sources/linux/include/uapi/linux/if_vlan.h

## Purpose
Defines the legacy VLAN ioctl ABI, VLAN device flags, naming modes, and vlan_ioctl_args payload.

## Important APIs/Data Structures
This UAPI header exposes include guard `_UAPI_LINUX_IF_VLAN_H_`, 0 object-like macros, 0 function-like macros, 1 named struct/union declarations, 3 enum declarations. Named structures/unions: `vlan_ioctl_args`. Enum namespaces: `vlan_ioctl_cmds`, `vlan_flags`, `vlan_name_types`. Function-like helper macros: none. Dominant constant families: none.

Representative constants and aliases:
- No object-like constants are defined locally.

## Control Flow
User space fills vlan_ioctl_args with a command, device names, VLAN ID, QoS mapping, flags, or naming type and submits it to the VLAN ioctl handler.

For compiler-facing analysis, the only direct execution-like behavior is preprocessing: include guards select one definition set, `#include` directives pull in prerequisite type/ioctl/socket definitions, and macros or enum ordinals become constants consumed by kernel and user-space code.

## Dependencies
Direct includes: none. These dependencies provide fixed-width integer types, socket address families, byte-order helpers, ioctl encoders, or neighboring protocol structures needed for the exported ABI. The report was prepared from this listed source file and its literal include list only.

## Integration Points
vconfig-style tooling, VLAN netdevice code, and compatibility paths predating rtnetlink VLAN configuration use this header.

Because this file is under `include/uapi`, its values are part of the kernel-user boundary. Consumers should treat structure layout, ioctl/netlink/socket option numbers, enum ordinals, and macro values as compatibility-sensitive.

## Risks
The command union is context-dependent; IFNAMSIZ-length names and VLAN ID/QoS fields must be interpreted according to cmd.

General UAPI risks also apply: padding and alignment must remain stable, values may be sparse or reserved for compatibility, and new constants should be appended in the correct namespace rather than renumbering existing entries.

## Test/Build Signals
Header builds, legacy VLAN ioctl tests, and compatibility with rtnetlink-created VLAN devices are signals. Additional low-level signals are successful UAPI header export, C compilation in both kernel and user-space include contexts, and cross-architecture checks for any structures or ioctl numbers encoded by this header.
