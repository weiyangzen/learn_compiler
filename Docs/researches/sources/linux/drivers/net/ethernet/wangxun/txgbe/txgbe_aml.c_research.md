# Research: sources/linux/drivers/net/ethernet/wangxun/txgbe/txgbe_aml.c

## Purpose
`txgbe_aml.c` implements AML-family TXGBE support for GPIO module events, firmware host-interface operations, SFP/QSFP module identification, link mode selection, fixed-state phylink setup, and MAC link up/down behavior for 10/25/40G variants.

## important APIs/data structures
Public functions include `txgbe_gpio_init_aml()`, `txgbe_gpio_irq_handler_aml()`, `txgbe_test_hostif()`, `txgbe_read_eeprom_hostif()`, `txgbe_set_phy_link()`, `txgbe_identify_module()`, `txgbe_setup_link()`, and `txgbe_phylink_init_aml()`. It uses `struct wx`, `struct txgbe`, host-interface command structs, `struct txgbe_sff_id`, phylink link mode/interface bitmaps, and GPIO bits.

## control flow
GPIO init enables module reset/presence interrupts, and the GPIO IRQ handler schedules service work by setting `WX_FLAG_NEED_MODULE_RESET`. Service work later calls `txgbe_identify_module()`, which checks module presence, queries firmware for module information, validates SFP/QSFP identifiers, translates module capabilities into phylink modes, and sets `WX_FLAG_NEED_LINK_CONFIG`. Link configuration calls firmware to set speed/autoneg/duplex. Phylink callbacks reconfigure MAC, flow control, Tx/Rx enablement, PTP cyclecounter, and VF link notifications.

## Dependencies
Dependencies include Linux phylink, iopoll, PCI, PHY APIs, shared `wx_type.h`, `wx_lib.h`, `wx_ptp.h`, `wx_hw.h`, `wx_sriov.h`, and local `txgbe_type.h`, `txgbe_aml.h`, `txgbe_hw.h`.

## integration points
`txgbe_main.c` service tasks, up/down paths, and probe PHY setup use these functions. `txgbe_irq.c` uses the GPIO IRQ handler. `txgbe_ethtool.c` uses module EEPROM reads and AML link settings for ethtool.

## Risks
Module capability parsing is hardware/firmware contract sensitive. This snapshot has a duplicated `} else {` in the SFP passive cable branch, which is a serious build/control-flow risk. Link mode state changes depend on service task scheduling and firmware responsiveness. Failed module identification leaves link configuration pending.

## test/build signals
Runtime signals include GPIO module reset interrupts, successful firmware host-interface responses, ethtool module EEPROM reads, correct advertised link modes for SFP/QSFP modules, phylink fixed-link startup, and VF link notifications on carrier changes.
