# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_type_e610.h

## Purpose

This header defines E610-specific ixgbe hardware and firmware contracts. It covers Shadow RAM and flash layout, Admin Command Interface opcodes and command payloads, PHY/link capability records, NVM update structures, hardware capability containers, link status state, ACI event state, and flash-bank version metadata used by E610-capable ixgbe code.

## Important APIs/Data Structures

- E610 Shadow RAM, NVM, OROM, and netlist layout constants include `IXGBE_E610_SR_*`, `IXGBE_NETLIST_*`, CSS header offsets, bank-selection bits, checksum words, and image version masks.
- ACI register and protocol constants include `IXGBE_PF_HIDA(_i)`, `IXGBE_PF_HIBA(_i)`, `IXGBE_PF_HICR`, firmware API version values, descriptor size, buffer size, send timeouts, and `enum ixgbe_aci_opc`.
- Direct and indirect ACI command payloads include structures for expanded errors, RXEN disable, PHY capability/configuration, auto-negotiation restart, link status, event masks, link topology, topology pins, port identify LEDs, SFF EEPROM access, NVM read/write/erase/activate/checksum, package data, and component table checks.
- Link and PHY state is represented by `struct ixgbe_aci_cmd_get_phy_caps_data`, `struct ixgbe_aci_cmd_set_phy_cfg_data`, `struct ixgbe_aci_cmd_get_link_status_data`, and the driver-facing `struct ixgbe_link_status`.
- Capability and firmware image state includes `struct ixgbe_hw_caps`, `struct ixgbe_hw_func_caps`, `struct ixgbe_hw_dev_caps`, `struct ixgbe_orom_info`, `struct ixgbe_nvm_info`, `struct ixgbe_netlist_info`, `struct ixgbe_bank_info`, and `struct ixgbe_flash_info`.
- Admin event/locking state is represented by `struct ixgbe_aci_event` and `struct ixgbe_aci_info`, with libie admin queue descriptors and status codes.

## Control Flow

The header itself is declarative, but it defines the firmware command flow used by E610 code. A caller builds a `libie_aq_desc` with an opcode from `enum ixgbe_aci_opc`, attaches one of the direct or indirect command structs declared here, optionally points the descriptor at an external DMA buffer, writes through PF host-interface registers, and waits according to the synchronous or asynchronous timeout constants.

PHY and link control follow a capability-to-configuration pattern: firmware reports capabilities with `ixgbe_aci_cmd_get_phy_caps` and `ixgbe_aci_cmd_get_phy_caps_data`; software derives a `ixgbe_aci_cmd_set_phy_cfg_data`; then link is applied or restarted with `ixgbe_aci_cmd_set_phy_cfg`, `ixgbe_aci_cmd_restart_an`, and link status is read or delivered as an event through `ixgbe_aci_cmd_get_link_status_data`. NVM and flash flows use bank pointers and control-word bits to determine active/inactive banks, read or write modules, validate checksums, and interpret pending reset or image-activation requirements.

## Dependencies

- `linux/net/intel/libie/adminq.h` supplies `struct libie_aq_desc` and `enum libie_aq_err` used by ACI event and status tracking.
- Kernel bit and mask helpers such as `BIT`, `BIT_ULL`, `GENMASK`, and `GENMASK_ULL` are assumed through included kernel headers.
- The parent `ixgbe_type.h` embeds several E610-defined structures into shared ixgbe state, so this header is part of the broader ixgbe hardware contract rather than a standalone module.

## Integration Points

- E610 MAC, PHY, link, NVM, and firmware-management code use these ACI structures to talk to firmware instead of relying only on legacy direct register programming.
- `struct ixgbe_hw` from `ixgbe_type.h` stores `struct ixgbe_aci_info`, `struct ixgbe_flash_info`, `struct ixgbe_hw_dev_caps`, and `struct ixgbe_hw_func_caps`, making these definitions visible to shared code.
- Link management integrates with ethtool and netdev carrier handling through the driver-facing `struct ixgbe_link_status` and link speed/FEC/module fields.
- Firmware update and inventory paths integrate through NVM/OROM/netlist version structures, component table structures, bank-selection enums, pending-image flags, and security/update capability flags.
- SFP/QSFP module and topology operations integrate through SFF EEPROM, topology-node, GPIO/pin, and port-identification LED command definitions.

## Risks

- ACI command layouts are firmware ABI. Field size, endian annotation, packing, opcode, or timeout mistakes can cause firmware command failures or misinterpreted responses.
- The file contains command/opcode aliasing, including opcode `0x0707` for both write activate and Shadow RAM dump. Call sites must disambiguate by command context and flags.
- Link status and PHY capability fields are densely bit-packed. Incorrect masks can advertise unsupported media, FEC, EEE, pause, or speed modes.
- NVM update paths are high risk because bank pointers, activation flags, checksum commands, and reset-level responses directly affect persistent device firmware.
- Some comments refer to ICE-style PHY type definitions while names are ixgbe-prefixed, which signals likely shared lineage and requires care when porting or auditing code.

## Test/Build Signals

- Build coverage should include E610-enabled ixgbe objects so every ACI structure embedded by `ixgbe_type.h` is visible to the compiler.
- Firmware command smoke tests should confirm `get_ver`, device/function capability listing, PHY capability reads, link status reads/events, SFF EEPROM reads, and NVM checksum verification.
- Runtime health signals include correct firmware API version negotiation, valid ACI `last_status`, successful lock-serialized admin commands through `struct ixgbe_aci_info`, stable link events, and sane flash inventory for NVM, OROM, and netlist banks.
- Update-path validation should explicitly test checksum, pass-component-table interpretation, pending reset flags, and recovery/rollback register reporting.
