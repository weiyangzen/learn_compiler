# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/commands.h

## Purpose

This header is the central firmware command ID registry for iwlwifi. It names legacy command opcodes, grouped command groups, system subcommands, and statistics subcommands, and documents the payload structures associated with many IDs.

## Important APIs/data structures

- `enum iwl_mvm_command_groups` assigns group numbers for legacy, system, MAC, PHY, data path, scan, location, BT coexistence, protocol offload, regulatory/NVM, debug, and statistics commands.
- `enum iwl_legacy_cmds` maps many historical command IDs such as ALIVE, TX, scan, station, binding, power, RX, debug, D3, and WoWLAN commands.
- `enum iwl_system_subcmd_ids` defines grouped system commands including shared memory config, init extended config, firmware error recovery, RFI, feature control, and system statistics.
- `enum iwl_statistics_subcmd_ids` defines operational statistics notification IDs.

## Control flow

Driver code combines these IDs with command header helpers to build host commands and register notification handlers. Legacy IDs are sent in the legacy or long group; newer APIs use group/opcode pairs. Receivers use the same IDs to demultiplex firmware responses and asynchronous notifications.

## Dependencies

The header mostly stands alone but refers in comments to payload types declared throughout `fw/api/*`. It is included by many iwlwifi modules that need stable command IDs.

## Integration points

Nearly every firmware interaction integrates through this file: startup, scanning, TX/RX, station management, power management, WoWLAN, regulatory updates, debug, and statistics. It also links user-visible driver behavior to firmware ABI versioning.

## Risks

Command IDs are ABI constants. Renumbering, reusing, or sending a payload with the wrong ID can trigger firmware errors or undefined behavior. The comments document expected payloads, but actual senders must still select the right version using firmware capabilities.

## Test/build signals

Build signals are broad compilation across iwlwifi. Runtime signals include absence of `REPLY_ERROR` for command dispatch, successful notification registration by ID, and feature tests that exercise legacy and grouped command paths.
