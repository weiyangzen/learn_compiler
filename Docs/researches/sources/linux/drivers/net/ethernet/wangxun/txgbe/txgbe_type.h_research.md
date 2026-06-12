# Research: sources/linux/drivers/net/ethernet/wangxun/txgbe/txgbe_type.h

## Purpose
This header is the TXGBE PF driver’s main hardware contract. It defines PCI IDs, subsystem/media IDs, register offsets, bit masks, Flow Director formats, SFP firmware command payloads, software-node state, IRQ state, and the main `struct txgbe` private extension around shared `struct wx`.

## important APIs/data structures
- Device and subsystem IDs: `TXGBE_DEV_ID_*`, SFP/copper/backplane/MAC interface IDs, and revision IDs.
- Register definitions for reset, probe/control, GPIO, miscellaneous interrupts, port status, I2C base, XPCS IDA, Flow Director, and Amber Lite MAC registers.
- Flow Director types: `enum txgbe_atr_flow_type`, `union txgbe_atr_input`, `union txgbe_atr_hash_dword`, `struct txgbe_fdir_filter`, and `enum txgbe_fdir_pballoc_type`.
- Firmware/SFP payloads: `struct txgbe_sff_id`, `txgbe_hic_get_module_info`, `txgbe_hic_ephy_setlink`, `txgbe_hic_ephy_getlink`, and `txgbe_hic_i2c_read`.
- Link-support state: `struct txgbe_nodes`, `struct txgbe_irq`, and `struct txgbe`.

## control flow
This file does not execute logic but shapes control flow by giving other TXGBE files the constants and state layout used in initialization, interrupt handling, phylink/SFP setup, firmware commands, and Flow Director programming.

## Dependencies
- Linux property, IRQ, and PHY declarations.
- WangXun shared `wx_type.h` for shared MAC, PCI, netdev, and hardware abstractions.
- Consumers depend on Linux bitfield helpers such as `BIT()`, `GENMASK()`, and `FIELD_PREP()`.

## integration points
- Used by `txgbe_phy.c`, TXGBE main/IRQ/ethtool/FDIR code, and Amber Lite support files.
- `struct txgbe` embeds phylink-facing software nodes, PCS/platform-device handles, GPIO/clock resources, misc IRQ domain state, FDIR lists, and ethtool link mode masks.
- Register definitions are consumed by shared WangXun accessors such as `rd32()`, `wr32()`, and `wr32m()`.

## Risks
- The enum contains a duplicate `TXGBE_ATR_FLOW_TYPE_TCPV4` entry in this snapshot, which is a compile-time risk unless the source is intentionally preprocessed or patched elsewhere.
- Register masks are hardware ABI; incorrect values can break reset, link, GPIO, FDIR, or SFP operation.
- `struct txgbe` is widely shared, so field lifetime and ownership changes can affect probe, IRQ, phylink, FDIR, and remove paths at once.

## test/build signals
- A successful TXGBE build validates the register/macro syntax and type declarations.
- Runtime coverage should include device ID matching, SFP/copper link setup, FDIR add/remove, mailbox firmware commands, and misc IRQ handling.
