# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_common.c

## Purpose

`ixgbe_common.c` is the shared hardware-support layer for the ixgbe family. It implements generic MAC, NVM/EEPROM, flow-control, link, address-filter, VLAN/VMDq, firmware-host-interface, thermal-sensor, LED, PCIe, and reset-adjacent helpers that per-device ixgbe code wires into `struct ixgbe_mac_operations`, `struct ixgbe_eeprom_operations`, and PHY operation tables. The file is not a Linux netdev datapath implementation by itself; it is the common register-programming and device-state library consumed by the rest of the driver.

## Important APIs and Data Structures

The central input object is `struct ixgbe_hw`, especially `hw->mac`, `hw->phy`, `hw->eeprom`, `hw->fc`, `hw->bus`, and `hw->addr_ctrl`. Major exported helper families include hardware lifecycle (`ixgbe_init_hw_generic`, `ixgbe_start_hw_generic`, `ixgbe_start_hw_gen2`, `ixgbe_stop_adapter_generic`, `ixgbe_clear_hw_cntrs_generic`), NVM access (`ixgbe_init_eeprom_params_generic`, EERD/EEWR readers and writers, bit-bang readers and writers, checksum helpers), address filtering (`ixgbe_set_rar_generic`, `ixgbe_clear_rar_generic`, multicast table helpers, VLAN filter helpers), flow control (`ixgbe_setup_fc_generic`, `ixgbe_fc_enable_generic`, `ixgbe_fc_autoneg`, `ixgbe_negotiate_fc`), management firmware (`ixgbe_host_interface_command`, `ixgbe_hic_unlocked`, `ixgbe_set_fw_drv_ver_generic`), and link support (`ixgbe_check_mac_link_generic`, `ixgbe_setup_mac_link_multispeed_fiber`, `ixgbe_set_soft_rate_select_speed`).

Important static helpers include EEPROM semaphore and SPI bit-bang primitives (`ixgbe_acquire_eeprom`, `ixgbe_ready_eeprom`, `ixgbe_shift_out_eeprom_bits`, `ixgbe_shift_in_eeprom_bits`), PCIe-primary-disable handling (`ixgbe_disable_pcie_primary`, `ixgbe_pcie_timeout_poll`), multicast vector calculation, VLVF slot search, and thermal ETS data parsing.

## Control Flow

Initialization generally starts with `ixgbe_init_hw_generic`, which calls the device-specific `reset_hw` operation and then `start_hw`. `ixgbe_start_hw_generic` detects media, identifies PHY, clears VLAN and statistic state, disables PCIe no-snoop, configures flow control if supported, records whether a crosstalk workaround is needed, and marks the adapter as running. `ixgbe_start_hw_gen2` then clears per-queue rate limiters on second-generation devices.

Shutdown flows through `ixgbe_stop_adapter_generic`: set `adapter_stopped`, disable Rx, mask interrupts, flush pending interrupt state, software-flush Tx and Rx queues, wait briefly, then call `ixgbe_disable_pcie_primary` to avoid PCIe hangs. If primary-disable or transaction-pending polling does not complete, the code requests a double reset through `IXGBE_FLAGS_DOUBLE_RESET_REQUIRED`; `ixgbe_clear_tx_pending` later uses that flag to force loopback and clear PCIe buffers.

EEPROM access has two paths. EERD/EEWR helpers program hardware read/write command registers and poll completion. Bit-bang helpers acquire SW/FW and EEPROM grants, emit SPI opcodes over EEC bits, shift data in or out, and release the device grant and SW/FW semaphore. Checksum helpers read fixed NVM ranges plus pointed sections, compare or update `IXGBE_EEPROM_CHECKSUM`, and stop early on read failures.

Flow control setup writes advertisement bits based on requested mode and media type, then runtime enablement resolves autonegotiated mode, clears stale registers, programs MAC flow-control enable bits, watermarks, pause timers, and refresh thresholds. Link checking reads `IXGBE_LINKS`, optionally waits, filters known SFP crosstalk false positives, and maps link speed bits into ixgbe speed enums.

## Dependencies

This file includes Linux PCI, delay, scheduler, and netdevice APIs, then driver headers `ixgbe.h`, `ixgbe_common.h`, and `ixgbe_phy.h`. It depends heavily on register, bit, and enum definitions from `ixgbe_type.h` and on operation callbacks installed elsewhere in the driver. It uses kernel helpers such as `usleep_range`, `udelay`, `msleep`, `mdelay`, `FIELD_GET`, `BIT`, `is_valid_ether_addr`, `netdev_for_each_mc_addr`, endian conversion helpers, and PCI config-space access wrappers.

## Integration Points

The file is integrated through the ixgbe hardware operation tables. Device-specific files select these generic functions for MAC/NVM operations when the hardware family can share behavior. Netdev control paths call into these helpers indirectly when opening, stopping, resetting, setting multicast/VLAN filters, changing flow-control settings, probing device capabilities, or reporting NVM versions. DCB code relies on shared flow-control state and Rx packet-buffer programming. SR-IOV and virtualization paths use the RAR, VMDq, anti-spoof, VLAN, and SAN MAC helpers to map filters to pools.

## Risks

Most functions directly program hardware registers, so ordering and flushes matter. Several paths rely on semaphore acquisition and bounded polling; missed releases or timeout changes could deadlock EEPROM, firmware, or PHY access. VLAN/VLVF updates have explicit ordering to prevent packet leakage into a default pool. Flow-control watermark validation prevents XOFF floods and Tx hangs. The host-interface command path assumes dword alignment and a caller-provided buffer large enough for returned firmware data. Many helpers branch on `hw->mac.type`; adding new MAC types without auditing these switches can silently skip required programming.

## Test and Build Signals

Build coverage should come from compiling the ixgbe driver with this source and all hardware-family variants enabled. Runtime signals include successful probe/reset/open/close, valid NVM checksum reads, correct MAC and SAN address discovery, multicast and VLAN filter behavior, stable flow-control negotiation across copper/fiber/backplane media, no reset-time PCIe transaction hangs, and correct debug/log output from error branches. Hardware or emulator tests are important because most behavior is register side-effect based and cannot be fully validated by ordinary unit tests.
