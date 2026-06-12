# Research: sources/linux/drivers/net/ethernet/intel/e1000e/ich8lan.c

## Purpose

`ich8lan.c` is the hardware-family implementation for Intel ICH8/ICH9/ICH10 and PCH LAN controllers in the e1000e driver. It supplies MAC, PHY, and NVM operation callbacks, device-family `e1000_info` descriptors, platform power-management workarounds, flash/NVM bank handling, copper-link setup, LED handling, manageability checks, and silicon errata workarounds for many generations from ICH8 through newer PCH variants.

## Important APIs and Data Structures

- Flash control unions: `union ich8_hws_flash_status`, `union ich8_hws_flash_ctrl`, `union ich8_hws_flash_regacc`, and `union ich8_flash_protected_range` model hardware sequencing status/control, access permissions, and protected ranges.
- Initialization helpers: `e1000_init_mac_params_ich8lan`, `e1000_init_nvm_params_ich8lan`, `e1000_init_phy_params_ich8lan`, `e1000_init_phy_params_pchlan`, and `e1000_get_variants_ich8lan` fill `hw->mac`, `hw->phy`, and `hw->nvm` fields and operation pointers.
- Operation tables: `ich8_mac_ops`, `ich8_phy_ops`, `ich8_nvm_ops`, and `spt_nvm_ops` are the callback contracts consumed by the broader driver.
- Device descriptors: `e1000_ich8_info`, `e1000_ich9_info`, `e1000_ich10_info`, `e1000_pch_info`, `e1000_pch2_info`, and later PCH info structures encode flags, PBA sizing, maximum frame size, and selected NVM ops.
- NVM path: `e1000_valid_nvm_bank_detect_ich8lan`, `e1000_read_nvm_ich8lan`, `e1000_read_nvm_spt`, `e1000_write_nvm_ich8lan`, `e1000_update_nvm_checksum_ich8lan`, and `e1000_update_nvm_checksum_spt` manage shadow RAM and active/inactive flash banks.
- Link and power helpers include `e1000_check_for_copper_link_ich8lan`, `e1000_setup_link_ich8lan`, `e1000_setup_copper_link_ich8lan`, `e1000_setup_copper_link_pch_lpt`, `e1000_set_eee_pchlan`, `e1000_enable_ulp_lpt_lp`, suspend/resume workarounds, and K1/Kumeran helpers.

## Control Flow

Device setup enters through each `e1000_info` descriptor's `get_variants` callback, which calls MAC and NVM parameter initialization and then selects either ICH-era or PCH-era PHY initialization. MAC initialization sets copper media, MTA/RAR counts, manageability callbacks, LED callbacks, RAR handling, PCH LPT shared RAR behavior, and ICH8 Kumeran workaround state.

Hardware reset disables PCIe master access, masks interrupts, stops Rx/Tx, applies family-specific buffer or K1 state handling, optionally asserts PHY reset, acquires the software flag, issues global reset through `CTRL`, waits for PHY configuration, and clears interrupt/status conditions. Hardware initialization sets required device bits, reconfigures K1 parameters under the PHY semaphore, initializes LEDs, programs receive addresses and multicast table entries, sets link/flow control, configures Tx descriptor write-back thresholds, applies no-snoop and packet-loss workarounds, and clears counters.

NVM access uses a shadow-RAM model. Reads detect the active bank and merge modified shadow entries with flash contents. Writes only mark shadow entries modified. Checksum update commits shadow contents to the opposite bank, erases that bank, writes copied or modified words/dwords, marks the new bank valid, invalidates the old bank, clears shadow RAM, and reloads NVM.

Link change handling checks PHY link state, applies PCH-specific K1, TIPG, RX latency, PLL, packet-loss, EEE, LTR, and half-duplex workarounds, then delegates collision-distance and flow-control negotiation to generic MAC helpers.

## Dependencies

This file includes `e1000.h` and relies on driver-wide register macros such as `er32`, `ew32`, `E1000_WRITE_REG_ARRAY`, `e1e_rphy`, `e1e_wphy`, `e1e_flush`, and flash accessors local to this file. It depends on generic MAC helpers from `mac.c`, manageability declarations and constants from `manage.h`, PHY/NVM helpers declared elsewhere in the e1000e driver, Linux sleep/delay primitives, PCI device identifiers, and `struct e1000_hw`, `struct e1000_adapter`, `struct e1000_mac_info`, `struct e1000_phy_info`, `struct e1000_nvm_info`, and `struct e1000_dev_spec_ich8lan`.

## Integration Points

- The `e1000_info` constants are selected by the driver device-ID table outside this file and wire this implementation into probe/init flows.
- `ich8_mac_ops`, `ich8_phy_ops`, and NVM op tables are assigned to `hw` operation dispatch and invoked by shared e1000e code.
- Generic helpers from `mac.c` are used for receive address setup, multicast table programming, PCIe bus info, collision distance, flow control, and speed/duplex reporting.
- Public functions declared in `ich8lan.h` support suspend/resume, K1, ULP, EMI, jumbo, NVM write-protection, and PHY address-copy behavior from other driver paths.
- Manageability state is integrated through MAC `check_mng_mode` callbacks and FWSM/H2ME/SMBus programming.

## Risks

- Flash/NVM update code has high persistence risk: wrong bank selection, invalid signature writes, erase failures, or write-protection interactions can leave NVM changes unapplied or images invalid.
- Many paths require PHY/NVM/software semaphores; missing releases or calling helpers without required locks can deadlock firmware/driver access.
- Family gating by `hw->mac.type` is dense and easy to regress when adding a new PCH generation.
- Reset and power-management flows interact with management firmware, wake-on-LAN, ULP, DPG, SMBus, and PHY accessibility; incorrect ordering can break resume, wake, or link.
- Timing loops use microsecond/millisecond delays and hardware status polling; shortened waits can cause intermittent failures, while extended waits can hurt probe/resume latency.

## Test and Build Signals

- Build signal is successful compilation of the e1000e driver with this file, especially operation-table prototypes and generation-specific constants from `ich8lan.h`.
- Runtime signals include successful probe, `get_variants`, reset, NVM checksum validation, link negotiation, suspend/resume, WoL, and management firmware coexistence on affected ICH/PCH devices.
- Useful focused checks are link-up/down at 10/100/1000 full and half duplex, EEE-capable links, PCH LPT and newer ULP transitions, NVM read/checksum operations, and absence of semaphore timeout logs.
- Error logs such as "Flash controller busy", "No valid NVM bank present", "PHY Reset Asserted not set", "Error configuring flow control", or "Driver can't access device" indicate important regressions.
