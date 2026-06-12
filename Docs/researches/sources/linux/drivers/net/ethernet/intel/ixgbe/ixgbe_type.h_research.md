# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_type.h

## Purpose

This header is the central hardware contract for the ixgbe driver family. It defines PCI device IDs, register offsets, register bit masks, descriptor layouts, link-speed and media abstractions, MAC/PHY/NVM operation tables, and the main `struct ixgbe_hw` state object shared by the Intel 10GbE implementations, including newer E610 support pulled in through `ixgbe_type_e610.h`.

## Important APIs/Data Structures

- Device identity and register access are represented by `IXGBE_DEV_ID_*`, register offset macros such as `IXGBE_CTRL`, `IXGBE_EEC(_hw)`, `IXGBE_SWFW_SYNC(_hw)`, queue register macros, interrupt registers, flow-director registers, mailbox registers, and per-MAC `IXGBE_MVALS_INIT()` entries.
- Packet descriptors include `union ixgbe_adv_tx_desc`, `union ixgbe_adv_rx_desc`, and `struct ixgbe_adv_tx_context_desc`, with associated advanced descriptor command/status masks.
- Link abstractions include `ixgbe_link_speed`, `ixgbe_physical_layer`, `enum ixgbe_mac_type`, `enum ixgbe_phy_type`, `enum ixgbe_sfp_type`, `enum ixgbe_media_type`, `enum ixgbe_fc_mode`, and bus speed/width/type enums.
- Runtime state is organized in `struct ixgbe_hw`, with nested `ixgbe_mac_info`, `ixgbe_phy_info`, `ixgbe_eeprom_info`, `ixgbe_link_info`, `ixgbe_bus_info`, `ixgbe_fc_info`, mailbox state, E610 ACI/flash capability state, and firmware log state.
- Polymorphic device behavior is described by function-pointer tables: `struct ixgbe_mac_operations`, `struct ixgbe_eeprom_operations`, `struct ixgbe_phy_operations`, `struct ixgbe_link_operations`, and the top-level `struct ixgbe_info` probe-time descriptor.
- NVM, host-interface, thermal sensor, Flow Director ATR, flow-control delay, virtualization queue, and mailbox structures define the wire and register-facing formats consumed by implementation files.

## Control Flow

This file does not execute code, but it shapes almost every ixgbe control path. Probe code selects a `struct ixgbe_info`, copies operation tables into `struct ixgbe_hw`, initializes per-MAC register-value arrays through `hw->mvals`, and later invokes operations such as reset, start, link setup, EEPROM reads, PHY accesses, mailbox actions, and anti-spoofing through the table fields declared here.

Register macros also encode indirect control flow. Many hardware paths choose offsets or bit definitions through `IXGBE_BY_MAC(_hw, field)`, allowing common code to use `IXGBE_EEC(hw)`, `IXGBE_FLA(hw)`, `IXGBE_SWSM(hw)`, I2C masks, and similar macros without hard-coding a generation-specific address. Descriptor and Flow Director unions define the memory layouts that Tx/Rx fast paths fill or consume before hardware DMA or writeback.

## Dependencies

- Linux kernel type and networking headers: `<linux/types.h>`, `<linux/mdio.h>`, and `<linux/netdevice.h>`.
- Intel shared firmware logging declarations from `<linux/net/intel/libie/fwlog.h>`.
- E610-specific Admin Command Interface, capability, link, and flash declarations from `ixgbe_type_e610.h`.
- Standard kernel bit helpers such as `BIT`, `GENMASK`, endian-qualified integer types, `ETH_ALEN`, and networking constants used by the included Linux headers.

## Integration Points

- Implementation files such as X540, X550, 82599, PHY, NVM, mailbox, and common helper modules consume these constants and operation table layouts.
- The PCI ID table and probe path rely on the `IXGBE_DEV_ID_*` constants and `struct ixgbe_info` descriptors to select the right MAC family behavior.
- The Linux netdev data path depends on the advanced Tx/Rx descriptor definitions and offload masks for checksum, TSO, VLAN, FCoE, RSS, Flow Director, and status/error decoding.
- SR-IOV and virtualization code use mailbox definitions, PF/VF register macros, VMDq constants, queue maps, and anti-spoofing operation hooks.
- E610 integration adds ACI, firmware, flash, capabilities, link status, and libie firmware logging fields directly into `struct ixgbe_hw`, so non-E610 code must tolerate those fields existing even when unused.

## Risks

- This is a high-coupling header. Small layout, enum, or macro changes can break many driver generations because common code and generation-specific files share the same `struct ixgbe_hw` contract.
- Register macros must match silicon documentation exactly; incorrect offsets or masks can corrupt device state, firmware handshakes, NVM, queue programming, or mailbox communication.
- Function-pointer table changes are ABI-like within the driver. Adding, removing, or reordering hooks requires coordinated updates to every `ixgbe_info` provider.
- Endianness and packed hardware layouts matter for descriptor, host-interface, and firmware structures. Treating `__le*` or `__be*` fields as host-order values would create subtle data-path or management bugs.
- E610 fields in the shared hardware object expand the driver contract beyond classic ixgbe devices, increasing the chance that generation-specific assumptions leak across MAC types.

## Test/Build Signals

- A normal kernel build of the ixgbe driver is the primary compile-time signal because this header is included widely and type/table mismatches surface quickly.
- Sparse/endian-aware checks are valuable for descriptor and firmware command structures using `__le*` and `__be*` types.
- Runtime signals include successful PCI probe for each supported MAC type, reset/start/link setup, Tx/Rx traffic with offloads enabled, NVM checksum operations, SR-IOV mailbox traffic, and ethtool register/link reporting.
- Hardware validation should include at least one classic X540/X550-style device and one E610-style device because the shared macros and `struct ixgbe_hw` now span both register/firmware models.
