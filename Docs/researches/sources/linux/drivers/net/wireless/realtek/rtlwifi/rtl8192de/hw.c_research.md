# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192de/hw.c

## Purpose
This file implements PCI RTL8192DE hardware operations: DBI access, hardware variable get/set wrappers, LLT/table and MAC initialization, full hardware bring-up, media state changes, BSSID filtering, interrupt control, power-off/card-disable sequencing, beacon register setup, interrupt mask updates, and suspend/resume register preservation.

## Important APIs/Data Structures
Important public functions include `rtl92de_read_dword_dbi`, `rtl92de_write_dword_dbi`, `rtl92de_get_hw_reg`, `rtl92de_set_hw_reg`, `rtl92de_hw_init`, `rtl92de_set_check_bssid`, `rtl92de_set_network_type`, `rtl92d_linked_set_reg`, `rtl92de_enable_interrupt`, `rtl92de_disable_interrupt`, `rtl92de_card_disable`, `rtl92de_interrupt_recognized`, `rtl92de_set_beacon_related_registers`, `rtl92de_set_beacon_interval`, `rtl92de_update_interrupt_mask`, `rtl92de_suspend`, and `rtl92de_resume`. It manipulates `struct rtl_priv`, `struct rtl_pci`, `struct rtl_hal`, `struct rtl_phy`, `struct rtl_ps_ctl`, and beacon-control cached state.

## Control Flow
Hardware initialization sets init flags, resets IQK state, powers on and initializes MAC/LLT under a global power/EFUSE lock, downloads firmware, configures firmware/H2C state, loads MAC/BB/RF tables, applies BB/RF post-configuration, enables CCK/OFDM blocks, programs common MAC registers, resets CAM and security, captures default PHY values, applies TX power, sets MAC address, configures ASPM backdoor, initializes DM, runs LC calibration, waits for RF LO readiness in dual-MAC/dual-PHY mode, and marks init ready. Hardware-variable set dispatch handles PCI-specific AC/ACM/RCR/join-BSS/TSF/interrupt migration and delegates common variables to `rtl92d_set_hw_reg`.

## Dependencies
It depends on rtlwifi core, EFUSE, base, regulatory, CAM, power-save, PCI, RTL8192D common register/definition/DM/FW/HW/PHY headers, and PCI-specific PHY/DM/FW/LED/SW/HW headers. It calls many PHY functions not in this listed subset, such as MAC/BB/RF config, IQ calibration, LC calibration, power-on/off checks, and BB/RF update configuration.

## Integration Points
This is the central PCI hardware operation implementation used by the RTL8192DE driver operation table. It bridges common RTL8192D services to PCI DMA rings, interrupt masks, beacon registers, firmware reserved pages, LED state, RF calibration, and mac80211 interface type changes.

## Risks
Bring-up and power-off are long hardware sequences with many magic register values and ordering constraints. Interrupts are disabled during beacon updates and mask changes; missing re-enable paths can break RX/TX. Join-BSS handling temporarily manipulates beacon/TX queue controls and reserved pages. Power-off interacts with global dual-MAC power state and firmware reset. Several functions assume PCI DMA ring state has already been allocated.

## Test/Build Signals
Build validates the operation surface and symbols from unlisted PCI PHY/SW/TRX files. Runtime signals include successful firmware load, MAC/BB/RF config, DMA ring start, interrupts, association, beacon behavior in AP/adhoc, card disable/resume, and absence of init timeout at RF LO readiness.
