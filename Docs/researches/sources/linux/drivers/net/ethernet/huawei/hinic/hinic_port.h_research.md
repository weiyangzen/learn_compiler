# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_port.h

## Purpose
`hinic_port.h` is the public interface and command payload definition file for HiNIC port management. It declares constants, enums, firmware command structures, statistics layouts, and function prototypes used by main, ethtool, SR-IOV, and hardware management paths.

## Important APIs/Data Structures
Important constants include `HINIC_RSS_KEY_SIZE`, `HINIC_RSS_INDIR_SIZE`, version string lengths, stats version, loopback bounds, and SFP EEPROM size. Enums model Rx mode bits, link state, port/function state, autoneg, duplex, speed, link mode, port type, valid link settings, and TSO state. Structures cover MAC, MTU, VLAN, Rx mode, link, capabilities, link settings, offload configs, RSS templates/context/indirection/hash engine, vport and physical port statistics, rate limits, spoof check, pause, PFC, loopback, LED, SFP, and firmware update payloads. Function prototypes expose all port management operations.

## Control Flow
The header does not run code. It defines the data contracts passed into `hinic_port_msg_cmd`, `hinic_hilink_msg_cmd`, and command queue helpers. Callers fill these structures, the port implementation sends them to firmware, and response status/output fields are inspected.

## Dependencies
It includes Linux type, ethtool, ethernet, and bitops headers, and depends on `hinic_dev.h` for `struct hinic_dev` and related device context. Many structures embed firmware status/version/reserved headers.

## Integration Points
`hinic_port.c` implements most prototypes. `hinic_main.c` calls these APIs for netdev lifecycle and feature management. `hinic_sriov.c` reuses MAC, VLAN, rate, spoof, and link structures for VF operations. EtHTool code outside this work item uses the stats and link-setting definitions.

## Risks
This file contains many firmware-facing binary layouts, so field order, width, and reserved bytes are part of the ABI. Duplicate `STD_SFP_INFO_MAX_SIZE` definitions are benign but indicate maintenance risk. Typos such as `hinic_set_vlan_fliter` are part of the exported internal API and cannot be casually renamed without touching callers.

## Test/Build Signals
Build signals include all users compiling against the prototypes and structure definitions. Runtime validation comes from successful port command execution, ethtool query/set paths, stats retrieval, offload toggles, RSS configuration, SFP reads, VF policy commands, and link-setting operations.
