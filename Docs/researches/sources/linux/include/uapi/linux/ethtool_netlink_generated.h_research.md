# Research: sources/linux/include/uapi/linux/ethtool_netlink_generated.h

## Purpose
This is the generated UAPI contract for the generic netlink ethtool family. It is generated from `Documentation/netlink/specs/ethtool.yaml` and exposes the family name, version, all command IDs, multicast group name, and attribute IDs for ethtool netlink operations.

## Important APIs/Data Structures
The key constants are `ETHTOOL_GENL_NAME`, `ETHTOOL_GENL_VERSION`, and `ETHTOOL_MCGRP_MONITOR_NAME`. Enums define header flags, tunnel types, hardware timestamp sources, PSE events, common nested bitsets/strings, and many command-specific attribute sets for rings, link modes, link state, coalescing, pause, EEE, timestamps, cable tests, tunnels, FEC, module EEPROM, stats, PHC virtual clocks, PSE, RSS, PLCA, MAC merge, PHY, timestamp config, MSE, and notifications. `ETHTOOL_MSG_USER_*` and `ETHTOOL_MSG_KERNEL_*` define request, reply, and notification command IDs.

## Control Flow
There is no runtime code. The generated enums describe netlink serialization flow: userspace sends one `ETHTOOL_MSG_USER_*` command with nested `ETHTOOL_A_*` attributes; the kernel replies or notifies with the matching `ETHTOOL_MSG_KERNEL_*` command and attributes.

## Dependencies
The file is self-contained except for kernel netlink infrastructure using these numeric IDs. It is included by `ethtool_netlink.h`, which adds manually maintained cable/stat helpers.

## Integration Points
It integrates with YAML netlink generation, ethtool userspace tooling, kernel ethtool generic-netlink handlers, network drivers, and monitor subscribers on the `"monitor"` multicast group.

## Risks
Manual edits are explicitly forbidden because regeneration must preserve ABI stability. Attribute IDs and command IDs are append-only interfaces; renumbering or deleting values breaks existing netlink clients. Generated comments and enum grouping must remain synchronized with the YAML spec and kernel policies.

## Test/Build Signals
The strongest signal is successful regeneration with `tools/net/ynl/ynl-regen.sh` and clean compilation of consumers. Netlink YNL tests and ethtool command smoke tests should confirm that generated IDs match kernel policies.
