# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_x550.c

## Purpose
This file is the X550/X550EM hardware support layer for the Intel `ixgbe` PF driver. It fills X550-family MAC, PHY, EEPROM, mailbox, and link operation tables; implements X550-specific reset, firmware, EEPROM, PHY-token, SFP, flow-control, anti-spoofing, and malicious-driver-detection behavior; and exports the `ixgbe_info` descriptors used by PCI ID matching code to bind a device variant to the right operation set.

## Important APIs/Data Structures
- `ixgbe_X550_info`, `ixgbe_X550EM_x_info`, `ixgbe_x550em_x_fw_info`, `ixgbe_x550em_a_info`, and `ixgbe_x550em_a_fw_info` are the main integration objects. They select `ixgbe_mac_operations`, `ixgbe_eeprom_operations`, `ixgbe_phy_operations`, mailbox ops, media values, and optional link ops for each hardware family.
- `mac_ops_X550`, `mac_ops_X550EM_x`, `mac_ops_X550EM_x_fw`, `mac_ops_x550em_a`, and `mac_ops_x550em_a_fw` customize reset, link setup, SW/FW semaphore handling, IOSF access, firmware recovery checks, RX disable, MDD hooks, and anti-spoofing hooks.
- `phy_ops_X550`, `phy_ops_X550EM_x`, `phy_ops_x550em_x_fw`, `phy_ops_x550em_a`, and `phy_ops_x550em_a_fw` select direct MDIO, firmware-controlled PHY, token-protected PHY, and SFP/I2C behavior.
- EEPROM access is routed through host-interface commands by `ixgbe_read_ee_hostif_X550()`, `ixgbe_read_ee_hostif_buffer_X550()`, `ixgbe_write_ee_hostif_X550()`, checksum helpers, and `ixgbe_update_flash_X550()`.
- Firmware-controlled PHY operations use `ixgbe_fw_phy_activity()`, `ixgbe_get_phy_id_fw()`, `ixgbe_setup_fw_link()`, `ixgbe_reset_phy_fw()`, and `ixgbe_check_overtemp_fw()`.
- Exported helper APIs include `ixgbe_set_fw_drv_ver_x550()`, `ixgbe_set_source_address_pruning_x550()`, `ixgbe_set_ethertype_anti_spoofing_x550()`, `ixgbe_enable_mdd_x550()`, `ixgbe_disable_mdd_x550()`, `ixgbe_restore_mdd_vf_x550()`, and `ixgbe_handle_mdd_x550()`.

## Control Flow
Initialization starts when the selected `ixgbe_info` descriptor calls an invariant function such as `ixgbe_get_invariants_X550_x()` or the firmware variant. These seed X540-derived defaults, adjust PHY power behavior, and assign shared I2C/link addresses where needed.

PHY initialization is deferred until the PHY or SFP type is discoverable. `ixgbe_init_phy_ops_X550em()` sets LAN identity, reads `NW_MNG_IF_SEL`, configures I2C muxing for fiber, identifies the PHY/module, then rewrites MAC and PHY operation pointers based on media type and PHY type. Fiber paths go through SFP validation and CS4227/CS4223 setup. Copper paths configure internal KR/iXFI/SGMII links and may enable LASI interrupts for external Base-T PHY events. Firmware-controlled PHY paths avoid direct register access and issue host-interface activity commands.

Reset flow for X550EM devices is in `ixgbe_reset_hw_X550em()`: stop the adapter, clear pending Tx, configure MDIO speed, initialize PHY ops, start external PHY firmware if required, optionally set up SFP modules, reset PHY, choose MAC reset style based on current link and `force_full_reset`, poll for reset completion, perform double reset when flagged, restore the permanent MAC address, reinitialize receive addresses, and restore mux/MDIO settings.

Link setup branches by media and device ID. SFP modules use module-type validation plus either CS4227 line-side configuration or native SFI setup. Copper links use `ixgbe_setup_mac_link_t_X550em()` to choose internal link speed before delegating external PHY autoneg. KR/backplane and SGMII paths update IOSF registers and restart internal autonegotiation. Flow-control setup and autoneg callbacks are likewise media-specific.

MDD handling enables or disables Tx/Rx detection bits in `DMATXCTL` and `RDRXCTL`, maps blocked queues back to VFs using the active MRQC mode, reports malicious VFs in a bitmap, and clears WQBR registers to restore a VF.

## Dependencies
- Includes and relies on X540/common/PHY/mailbox definitions from `ixgbe_x540.h`, `ixgbe_type.h`, `ixgbe_common.h`, `ixgbe_mbx.h`, and `ixgbe_phy.h`.
- Uses register constants and structures from the wider `ixgbe` hardware model, including host-interface command layouts, IOSF registers, MDIO MMD registers, EEPROM pointer definitions, CS4227/CS4223 constants, and MRQC/WQBR queue mapping constants.
- Uses kernel primitives for delays, bit operations, field extraction, endian conversion, and MMIO register access through `IXGBE_READ_REG()`/`IXGBE_WRITE_REG()`.

## Integration Points
- The exported `ixgbe_info` objects are consumed by the main `ixgbe` probe/device table path to attach the correct operation tables to `struct ixgbe_hw`.
- The MAC operation hooks integrate with adapter start/stop/reset, link setup, flow-control setup, SR-IOV anti-spoofing, RX disable, firmware recovery, and MDD event processing in other driver modules.
- The PHY operation hooks integrate with generic PHY code but replace access with firmware activity commands, token-protected MDIO, CS4227 I2C, or unsupported stubs depending on hardware.
- EEPROM ops integrate with ethtool/NVM update paths through host-interface reads/writes and checksum validation/update.
- MDD and anti-spoofing helpers are callable from SR-IOV and virtualization control paths.

## Risks
- This file is highly hardware-stateful: incorrect semaphore, PHY-token, mux, or reset ordering can wedge shared MDIO/I2C resources or affect both ports.
- Firmware-controlled PHY and direct-MDIO PHY paths intentionally expose different capabilities; using a direct register op after a firmware PHY is selected should be treated as invalid.
- SFP handling treats missing modules as success in some setup flows so hotplug behavior depends on later detection paths.
- Link setup contains many device-ID and media-specific branches; regressions can be limited to only one X550EM subvariant and be hard to catch without hardware coverage.
- MDD queue-to-VF mapping depends on MRQC mode. A wrong divisor can report or restore the wrong VF.

## Test/Build Signals
- Build coverage should include `ixgbe` with X550/X550EM device tables so all operation tables and exported symbols resolve.
- Useful runtime signals are successful probe/reset on X550, X550EM_x, x550em_a, and firmware-controlled PHY variants; SFP insertion/removal; Base-T link changes; firmware recovery mode detection; EEPROM checksum validation; and ethtool-triggered NVM access.
- SR-IOV validation should cover source-address pruning, ethertype anti-spoofing, MDD enable/disable, MDD event reporting, and VF restoration.
- Hardware tests should include copper, backplane, SGMII, native SFP, and CS4227/CS4223 SFP paths because the operation tables intentionally diverge by media.
