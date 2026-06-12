# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_e610.c

## Purpose

`ixgbe_e610.c` is the E610-specific hardware support implementation for the ixgbe driver. It adapts the older ixgbe operation model to E610 firmware-controlled hardware by using the Admin Command Interface (ACI) for firmware commands, PHY/link management, NVM access, flash-bank metadata, firmware logging, resets, and operation-table registration.

The file culminates in `ixgbe_e610_info`, which binds E610 MAC, PHY, EEPROM, mailbox, and invariant callbacks into the common ixgbe device-description model.

## Important APIs/Data Structures

- ACI command helpers: `ixgbe_aci_send_cmd()`, `ixgbe_aci_get_event()`, `ixgbe_fill_dflt_direct_cmd_desc()`, and the internal `ixgbe_aci_send_cmd_execute()` move `struct libie_aq_desc` descriptors and optional payloads through HICR/HIDA/HIBA registers.
- Resource ownership helpers: `ixgbe_acquire_res()`, `ixgbe_release_res()`, `ixgbe_acquire_nvm()`, and `ixgbe_release_nvm()` serialize firmware-owned shared resources such as NVM.
- Capability discovery: `ixgbe_aci_list_caps()`, `ixgbe_discover_dev_caps()`, `ixgbe_discover_func_caps()`, and `ixgbe_get_caps()` populate `struct ixgbe_hw_dev_caps`, `struct ixgbe_hw_func_caps`, and common capability fields.
- Link/PHY APIs: `ixgbe_aci_get_phy_caps()`, `ixgbe_aci_set_phy_cfg()`, `ixgbe_aci_get_link_info()`, `ixgbe_check_link_e610()`, `ixgbe_setup_phy_link_e610()`, `ixgbe_get_media_type_e610()`, and flow-control helpers translate firmware link state into ixgbe link speed, media, SFP, EEE, and pause-mode state.
- NVM/flash APIs: `ixgbe_aci_read_nvm()`, `ixgbe_aci_update_nvm()`, `ixgbe_aci_erase_nvm()`, `ixgbe_read_flat_nvm()`, EEPROM read/checksum functions, and version readers for active/inactive NVM, Option ROM, and netlist data.
- Operation tables: `mac_ops_e610`, `phy_ops_e610`, `eeprom_ops_e610`, and `ixgbe_e610_info` connect this implementation to the shared driver.

## Control Flow

ACI command flow starts with a caller filling a descriptor, usually through `ixgbe_fill_dflt_direct_cmd_desc()`. `ixgbe_aci_send_cmd()` optionally snapshots retryable commands, locks `hw->aci.lock`, and calls `ixgbe_aci_send_cmd_execute()`. The executor validates HICR state, writes descriptors and indirect buffers to hardware registers, triggers the command bit, polls for synchronous and asynchronous completion, reads response descriptors, maps firmware return codes into `hw->aci.last_status`, and copies response payloads back to caller buffers.

Initialization and hardware bring-up flow is operation-table driven. `ixgbe_start_hw_e610()` gets firmware version data, then delegates to generic start helpers. `ixgbe_reset_hw_e610()` stops the adapter, clears pending Tx, initializes PHY state, takes the SW/FW semaphore, writes `IXGBE_CTRL_RST`, polls for reset completion, handles a double-reset flag, restores packet-buffer and address state, and refreshes the LAN ID.

PHY/link flow is firmware-centric. Link status is fetched with `ixgbe_aci_get_link_info()` and cached in `hw->link.link_info`; `ixgbe_get_link_status()` refreshes only when `hw->link.get_link_info` is set. Link setup derives requested PHY types from `hw->phy.autoneg_advertised`, masks them by supported firmware-reported PHY types, and writes an updated PHY configuration only when needed.

NVM flow uses resource ownership. Flat NVM reads are broken into ACI-sized chunks and, for Shadow RAM, constrained to sector boundaries and EEPROM size. Higher-level flash discovery first detects total flash size by probing with bisection, determines active banks from Shadow RAM control words, then reads active or inactive NVM/OROM/netlist version metadata through bank-offset helpers.

## Dependencies

- Includes local ixgbe headers: `ixgbe_common.h`, `ixgbe_e610.h`, `ixgbe_x550.h`, `ixgbe_type.h`, `ixgbe_x540.h`, `ixgbe_mbx.h`, and `ixgbe_phy.h`.
- Relies on common ixgbe helpers and operation implementations such as generic MAC start/reset/address functions, X540 SW/FW semaphore helpers, X550 management-device detection support, mailbox ops, and generic PHY link-speed setup.
- Uses Linux kernel primitives for locking, allocation, polling, timing, bit operations, field extraction, endian conversion, netdev logging, and debugfs-backed firmware logging via `libie_fwlog`.
- Depends on E610 register definitions and ACI command structures/macros for HICR/HIDA/HIBA, NVM, link, PHY, capability, and flash-bank operations.

## Integration Points

- `ixgbe_e610_info` is the primary integration point for probe-time device selection.
- `mac_ops_e610` exposes E610-specific implementations to shared ixgbe code for link checking, reset, firmware version, media type, NVM version, flow control, receive disable, and firmware recovery/rollback mode checks.
- `phy_ops_e610` routes PHY identification, SFP detection, link setup, and low-power entry through firmware-backed commands.
- `eeprom_ops_e610` presents ACI-backed EEPROM reads, buffer reads, checksum validation, PBA string reads, and parameter initialization to common ethtool and driver paths.
- `ixgbe_fwlog_init()` bridges E610 ACI command submission into the shared `libie_fwlog` subsystem.
- `ixgbe_disable_rx_e610()` integrates with generic Rx shutdown but prefers the firmware `disable_rxen` path before falling back to direct `RXCTRL` writes.

## Risks

- ACI command handling is register-sequenced and timeout-sensitive. Incorrect HICR state interpretation can turn firmware busy, timeout, and invalid-state cases into hard I/O failures.
- Retry snapshotting in `ixgbe_aci_send_cmd()` allocates a full copy of the buffer but only initializes the first byte before later `memcpy()` restores `buf_size` bytes. That looks like an uninitialized restore risk for retryable commands with buffers.
- `ixgbe_discover_dev_caps()` and `ixgbe_discover_func_caps()` call `ixgbe_aci_list_caps()` but return `0` unconditionally after cleanup, even when the ACI query fails. That can hide capability-discovery failures from `ixgbe_get_caps()`.
- Flash-bank and version readers assume Shadow RAM pointers, CSS headers, OROM CIVD data, and netlist ID blocks are internally consistent. Corrupt or partially updated flash can produce `-EIO`, `-ENODATA`, or `-EINVAL` at several levels.
- Reset performs low-level hardware state changes and has a double-reset loop. Semaphore acquisition failures return `-EBUSY`, and reset polling failures are logged as adapter errors.
- Some commands intentionally degrade failures, such as `ixgbe_aci_get_netlist_node()` returning `-EOPNOTSUPP` for any ACI send failure, which can make root-cause diagnosis harder.

## Test/Build Signals

- This file is build-covered when E610 support is compiled into ixgbe; missing prototypes, struct fields, or macros should surface as driver build errors.
- Runtime smoke signals include successful probe with `ixgbe_e610_info`, firmware version population, capability discovery, link status updates, EEPROM checksum validation, and populated flash/NVM/OROM/netlist versions.
- Ettool exercises many exported paths: link settings, pause parameters, EEPROM reads, firmware version refresh, LED identify, and timestamp capability all indirectly depend on this file.
- Error-path validation should include ACI busy/timeouts, no-event ACI event reads, blank NVM mode, invalid Shadow RAM checksum, link down with media present, no media present, and reset polling failure.
- Hardware or simulated register tests are required for meaningful confidence because the main behaviors depend on device registers and firmware ACI responses.
