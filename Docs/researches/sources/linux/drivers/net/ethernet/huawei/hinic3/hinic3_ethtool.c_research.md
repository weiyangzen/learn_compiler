# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_ethtool.c

## Purpose
Provides ethtool support for driver info, message level, link settings, and link state. It translates HINIC3 firmware-reported port modes into Linux ethtool link mode bitmaps.

## Important APIs/Data Structures
The exported entry point is `hinic3_set_ethtool_ops()`. Static `hinic3_ethtool_ops` wires `.get_link_ksettings`, `.get_drvinfo`, `.get_msglevel`, `.set_msglevel`, and `.get_link`. `struct hw2ethtool_link_mode` maps HINIC3 `LINK_MODE_*` values to ethtool bits and speeds. `struct hinic3_link_settings` is a local aggregate for supported/advertised bitmaps and base link fields.

## Control Flow
`hinic3_get_drvinfo()` fills driver and bus strings and fetches firmware version with `hinic3_get_mgmt_version()`. Link settings query port info, add supported/advertised speed bits, query link status to decide speed/duplex or unknown values, map module wire type to ethtool port type, set autoneg bits, and for PFs query pause settings. The result is copied into `ethtool_link_ksettings`.

## Dependencies
Depends on Linux ethtool, netdev, PCI helpers, `hinic3_lld.h` for driver name, `hinic3_hw_comm.h` for firmware version, and `hinic3_nic_cfg.h` for port/link/pause queries and link mode enums.

## Integration Points
`hinic3_main.c` installs these ops during NIC probe via `hinic3_assign_netdev_ops()`. Link and port data come from firmware mailbox commands implemented in `hinic3_nic_cfg.c` and `hinic3_hw_comm.c`.

## Risks
Hardware link mode bitmaps must stay aligned with `enum mag_cmd_link_mode`; missing mappings underreport capabilities. VF paths skip pause queries, so user-visible output differs between PF and VF. Firmware query failures leave ethtool calls failing or with incomplete driver info.

## Test/Build Signals
Validate with `ethtool -i`, `ethtool <dev>`, and link up/down cases across supported speeds. Build signals include availability of newer ethtool link-mode constants such as 200G modes in the target kernel.
