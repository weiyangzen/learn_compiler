# Research: sources/linux/drivers/net/ethernet/wangxun/ngbe/ngbe_hw.c

## Purpose
`ngbe_hw.c` implements ngbe-specific hardware reset and EEPROM checksum validation support on top of shared libwx hardware helpers.

## important APIs/data structures
The exported local APIs are `ngbe_eeprom_chksum_hostif()`, `ngbe_sfp_modules_txrx_powerctl()`, and `ngbe_reset_hw()`. It uses `struct wx`, host-interface command structure `wx_hic_read_shadow_ram`, ngbe register constants, and common MAC/eeprom state under `wx->mac` and `wx->eeprom`.

## control flow
EEPROM checksum validation sends a firmware host-interface command and checks the management mailbox pass value. Reset stops the adapter, optionally asserts LAN reset for non-MDI MAC types, waits for reset completion, applies ngbe misc reset/GPIO setup, clears counters, reloads the permanent MAC, resets RAR entry count, initializes receive addresses, and restores PCI bus mastering.

## Dependencies
This file depends on Linux ethernet, iopoll, and PCI helpers, plus `wx_type.h`, `wx_hw.h`, `ngbe_type.h`, and `ngbe_hw.h`. It calls shared helpers including `wx_host_interface_command()`, `wx_stop_adapter()`, `wx_reset_misc()`, `wx_clear_hw_cntrs()`, `wx_get_mac_addr()`, and `wx_init_rx_addrs()`.

## integration points
`ngbe_main.c` calls `ngbe_reset_hw()` during probe and resume and uses `ngbe_eeprom_chksum_hostif()` during EEPROM validation. GPIO-controlled SFP power is used during reset/up/down flows.

## Risks
Reset sequencing is hardware-sensitive and varies by `mac_type`. A timeout in reset polling aborts initialization. GPIO control assumes specific board wiring where GPIO0 powers SFP Tx/Rx. EEPROM checksum failure blocks probe.

## test/build signals
Runtime signals include successful probe reset, valid EEPROM checksum, permanent MAC retrieval, and SFP power toggling on GPIO-controlled boards. Build signal is linkage through `ngbe-objs`.
