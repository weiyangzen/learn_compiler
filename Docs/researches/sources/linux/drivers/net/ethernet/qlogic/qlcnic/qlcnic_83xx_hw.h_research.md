# Research: sources/linux/drivers/net/ethernet/qlogic/qlcnic/qlcnic_83xx_hw.h

## Purpose

`qlcnic_83xx_hw.h` declares the 83xx/84xx-specific hardware interface for the `qlcnic` driver. It defines BAR/window/semaphore offsets, mailbox payload layouts, reset and IDC state, link/LED/stat/flash constants, 83xx extended register indexes, and prototypes for the functions implemented across the 83xx hardware, init, vNIC, minidump, and related files.

This header isolates generation-specific firmware and register contracts from the generic `qlcnic.h` abstractions.

## Important APIs and Data Structures

- Register and control macros define BAR length, CRB window locations, per-function semaphore lock/unlock offsets, link-state/link-speed registers, INTx registers, driver lock recovery constants, PEG state registers, firmware file names, and boot mode values.
- Mailbox payload structs include `struct qlcnic_sds_mbx`, `struct qlcnic_rds_mbx`, `struct __host_producer_mbx`, `struct qlcnic_rcv_mbx_out`, `struct qlcnic_add_rings_mbx_out`, `struct qlcnic_tx_mbx`, `struct qlcnic_tx_mbx_out`, `struct qlcnic_intrpt_config`, and `struct qlcnic_macvlan_mbx`.
- Firmware/reset state structs include `struct qlc_83xx_fw_info`, `struct qlc_83xx_reset`, and `struct qlc_83xx_idc`.
- Enums include VLAN operations, IDC device states, mailbox command types, mailbox response states, and extended register table indexes.
- Link, pause, LED, loopback, statistics, operation mode, capability, SR-IOV, and flash macros encode firmware bitfields used by `qlcnic_83xx_hw.c` and other 83xx files.
- Function prototypes expose 83xx operations for firmware versioning, mailbox commands, interrupts, context creation, NIC/PCI info, NAPI, flash access, IDC/reset, vNIC mode, minidump, stats, ethtool link/pause/diagnostics, AER, and template-header helpers.

## Control Flow

Generic driver code includes `qlcnic.h`, which includes this header, then dispatches into 83xx functions after probe installs 83xx operation tables. The prototypes here let generic code, 83xx init code, 83xx vNIC code, ethtool code, sysfs code, minidump code, and SR-IOV code share 83xx-specific helpers.

RX/TX context control flow uses the mailbox payload structs. Driver code fills `qlcnic_sds_mbx`, `qlcnic_rds_mbx`, or `qlcnic_tx_mbx`, sends a mailbox command, then interprets `qlcnic_rcv_mbx_out`, `qlcnic_add_rings_mbx_out`, or `qlcnic_tx_mbx_out` to store context IDs, producer CRBs, consumer CRBs, and interrupt masks.

IDC control flow uses `struct qlc_83xx_idc`, the `enum qlcnic_83xx_states` values, timeout constants, and shared-register indexes to coordinate multi-function firmware initialization, reset, quiesce, ready, failed, and vNIC states.

Flash control flow uses lock constants, flash controller addresses, read/write/erase signatures, status masks, and polling limits to serialize persistent flash operations across functions.

## Dependencies

The header depends on types declared before or through `qlcnic.h`, including `struct qlcnic_adapter`, `struct qlcnic_fw_dump`, `struct qlcnic_cmd_args`, `struct qlcnic_pci_info`, `struct qlcnic_info`, `struct qlcnic_host_sds_ring`, `struct qlcnic_host_tx_ring`, `struct net_device`, `struct work_struct`, `struct ethtool_link_ksettings`, and `struct ethtool_pauseparam`.

It relies on generic macros and types from local qlcnic headers, such as `QLCNIC_MAX_SDS_RINGS`, `QLCNIC_MAX_RDS_RINGS`, `QLC_FW_FILE_NAME_LEN`, `BIT_*`, `LSB`, `LSW`, and `MSW`. It also embeds endian-specific field ordering for mailbox structs through `__LITTLE_ENDIAN` and `__BIG_ENDIAN`.

## Integration Points

- `qlcnic_83xx_hw.c` consumes most constants, structs, and prototypes in this header for mailbox, flash, interrupt, link, diagnostics, and AER implementation.
- `qlcnic_83xx_init.c` uses reset, IDC, firmware file, boot, and driver-lock declarations.
- `qlcnic_83xx_vnic.c` uses vNIC, operation-mode, partition, and eSwitch-related declarations.
- `qlcnic_minidump.c` and firmware dump paths use template helper prototypes and minidump capability constants.
- Generic `qlcnic.h` references the 83xx inline capability helpers and embeds `struct qlc_83xx_reset` and `struct qlc_83xx_idc` in `struct qlcnic_hardware_context`.

## Risks

- Mailbox structs use endian-dependent field layouts and `__packed`; any field order or size change must match firmware exactly.
- Register-table enum indexes must remain synchronized with the concrete register arrays in `qlcnic_83xx_hw.c`. If an enum index and array order diverge, register reads and writes target the wrong hardware address.
- Flash constants encode low-level controller commands. Mistakes in write-enable, erase, bulk-write, or status polling values can corrupt firmware flash.
- IDC state values and timeout constants coordinate multiple PCI functions. Incorrect changes can cause reset storms, stuck quiesce states, or multiple functions attempting ownership-sensitive operations.
- The header exposes a broad set of prototypes from several implementation files. Removing or renaming functions requires checking every qlcnic build configuration, including optional SR-IOV and DCB paths.

## Test and Build Signals

- Build signals should include all qlcnic configurations that compile 83xx support, especially SR-IOV and DCB combinations, because this header declares functions used across those feature sets.
- Structure-layout validation should confirm mailbox payload sizes and offsets match firmware expectations on little-endian and big-endian builds.
- Register-table validation should compare `enum qlc_83xx_ext_regs` indexes with `qlcnic_83xx_ext_reg_tbl` order in `qlcnic_83xx_hw.c`.
- Runtime tests should cover mailbox context creation, interrupt configuration, IDC state transitions, driver-lock recovery, flash read/write/erase helpers, link and pause operations, and ethtool diagnostics.
- Error-path tests should force mailbox timeouts, flash lock timeouts, invalid link settings, unsupported VF operations, and reset/quiesce transitions.
