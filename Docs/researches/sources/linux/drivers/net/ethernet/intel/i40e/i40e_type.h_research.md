# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_type.h

## Purpose

`i40e_type.h` is the shared hardware type and descriptor definition header for the i40e driver. It describes device capabilities, link and PHY state, NVM update state, DCB configuration, AdminQ/HMC-backed hardware state, Rx/Tx descriptor layouts, Flow Director/filter programming descriptor fields, statistics layouts, filter-control settings, reset types, RSS/input-set masks, and Dynamic Device Personalization package structures.

## Important APIs/Data Structures

- Global limits and helpers include queue/VSI constants, timeout constants, `I40E_MS_TO_GTIME()`, the AdminQ callback typedef, and `I40E_DESC_UNUSED()` for circular descriptor accounting.
- Hardware identity/state enums include `enum i40e_mac_type`, `enum i40e_media_type`, `enum i40e_fc_mode`, `enum i40e_vsi_type`, `enum i40e_queue_type`, bus type/speed/width enums, `enum i40e_hw_flags`, and `enum i40e_reset_type`.
- Link, PHY, MAC, bus, flow-control, and NVM structures include `struct i40e_link_status`, `struct i40e_phy_info`, `struct i40e_mac_info`, `struct i40e_bus_info`, `struct i40e_fc_info`, `struct i40e_nvm_info`, `struct i40e_nvm_access`, and NVM update command/state enums.
- `struct i40e_hw_capabilities` and `struct i40e_hw` are the central hardware model, holding discovered feature support, resources, AdminQ state, HMC info, DCBX configs, capability bitmap, switch tags, debug mask, and error string.
- DCB data structures include ETS, PFC, application priority table, and `struct i40e_dcbx_config`.
- Rx descriptor definitions include `union i40e_16byte_rx_desc`, `union i40e_32byte_rx_desc`, Rx status/error/filter-status enums, status/error/ptype/length masks, extended-status fields, parser engine status bits, and programming-status descriptor masks.
- Tx descriptor definitions include `struct i40e_tx_desc`, `enum i40e_tx_desc_dtype_value`, command bits, length-field shifts, `struct i40e_tx_context_desc`, context command bits, TSO/MSS shifts, tunnel offload bits, and outer UDP checksum control.
- Filter programming definitions include `struct i40e_filter_program_desc`, qword field masks/shifts, destination/status/program-command enums, counter index fields, ATR mask, and `enum i40e_filter_type`.
- Statistics and control structures include `struct i40e_eth_stats`, `struct i40e_veb_tc_stats`, `struct i40e_hw_port_stats`, `struct i40e_filter_control_settings`, and `struct i40e_control_filter_stats`.
- DDP/package structures include version headers, generic segment headers, profile segment/section records, AQ section records, and profile info.

## Control Flow

- This header mostly defines data contracts rather than executable flow. Runtime code fills `struct i40e_hw` during probe and capability discovery, then later data-plane and control-plane code consults its capability bitmap, link info, DCBX config, NVM state, and resource counts.
- Tx/Rx code uses descriptor masks and shifts to pack hardware command fields and unpack Rx writeback status. `I40E_DESC_UNUSED()` is used before producer advancement to preserve one unused descriptor in circular rings.
- Flow Director programming code fills `struct i40e_filter_program_desc` using the qindex, flex offset, packet type, destination VSI, add/remove command, destination action, FD status action, counter enable, and FD ID fields defined here.
- Rx cleanup decodes `status_error_len` using status, error, packet type, length, timestamp, RSS/hash, and programming-status masks from this file.
- Tx offload setup writes context descriptors using TSO, timestamp, tunnel, outer IP length, NAT length, MSS, and L4 checksum fields defined here.
- Control-plane code outside this subset uses NVM update enums, module EEPROM constants, switch element types, filter-control settings, and DDP package structures to manage device configuration.

## Dependencies

- Includes UAPI Ethernet definitions plus local `i40e_adminq.h` and `i40e_hmc.h`, so this file sits above both AdminQ command formats and HMC memory-management state.
- Descriptor and capability constants are consumed by the Tx/Rx headers and implementation, main driver setup, AdminQ/common code, DCB code, devlink/NVM/DDP code, ethtool, and virtualization paths.
- Uses kernel integer types, endian-qualified fields, bit macros, bitmap declarations, and flexible array members.

## Integration Points

- `struct i40e_hw` is the primary integration point between PCI/device discovery, AdminQ operations, link management, DCB, NVM, HMC, Flow Director resource accounting, and debug logging.
- Descriptor definitions integrate directly with DMA coherent rings allocated by the Tx/Rx implementation and with hardware writeback semantics.
- Capability bits in `enum i40e_hw_flags` gate behavior such as writeback-on-ITR, expanded RSS packet types, AdminQ PHY access, Geneve/outer-UDP checksum offload, DCB support, and Wake-on-LAN features.
- DCB structures are used by queue selection and traffic-class mapping in the Tx path.
- Flow Director and filter-control structures integrate sideband/ATR filter programming with PF resource limits and hardware status reporting.
- DDP structures integrate package parsing and profile application with AdminQ and MMIO section delivery.

## Risks

- Many masks and shifts must match hardware documentation exactly; a one-bit error can break descriptor parsing, offloads, Flow Director, or hardware configuration.
- `I40E_DESC_UNUSED()` is simple but central; producer/consumer misuse can lead to descriptor ring full/empty ambiguity.
- `struct i40e_hw` is a broad shared state object. Changes to field semantics can ripple across probe, reset, link, AdminQ, NVM, DCB, Tx/Rx, and virtualization code.
- The 25G PHY capability offset compensates for an enum/bitfield gap; code adding PHY types must preserve that mapping.
- Programming-status descriptors share some bit positions with normal packet descriptor fields, so consumers must apply the correct interpretation before decoding packet metadata.
- Duplicate `I40E_TXD_FLTR_QW1_ATR_SHIFT`/`I40E_TXD_FLTR_QW1_ATR_MASK` definitions appear in the file; they are identical, but edits around them should avoid accidental divergence.
- Flexible array structures for NVM access and DDP package parsing require strict bounds checks in consuming code.

## Test/Build Signals

- Any change to this header should trigger a broad i40e build because it is included by both control-plane and data-plane code.
- Descriptor layout changes need runtime validation through Tx/Rx traffic with checksum offload, TSO, VLAN, RSS hash, Flow Director, XDP, and programming-status handling.
- Capability and link-state definitions should be validated by probe logs, ethtool feature reporting, link up/down transitions, and device-specific feature gates.
- NVM/DDP structures should be validated with read-only NVM information paths and profile/package parsing tests where available.
- DCB-related structures should be checked through traffic-class queue selection and priority mapping when DCB is enabled.
