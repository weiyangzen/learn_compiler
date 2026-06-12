# Research: sources/linux/drivers/net/ethernet/wangxun/txgbe/txgbe_aml.h

## Purpose
`txgbe_aml.h` declares AML-specific TXGBE helpers for GPIO, firmware host interface, module/link handling, and phylink initialization.

## important APIs/data structures
The header declares GPIO init/IRQ handling, host-interface test and EEPROM read, PHY link setup, module identification, link setup scheduling, and AML phylink initialization. Parameters use `struct wx`, `struct txgbe`, and host-interface EEPROM read structures.

## control flow
The header has no direct control flow. It exposes functions called from TXGBE probe, service work, IRQ handling, ethtool module EEPROM reads, and link setup paths.

## Dependencies
Consumers need declarations for `struct wx`, `struct txgbe`, `struct txgbe_hic_i2c_read`, and `irqreturn_t`, supplied by surrounding includes.

## integration points
`txgbe_main.c`, `txgbe_irq.c`, and `txgbe_ethtool.c` include this header for AML-specific behavior.

## Risks
Prototype drift affects multiple TXGBE units. The header makes AML behavior visible but does not encode which functions are valid only for `wx_mac_aml`/`wx_mac_aml40`, so callers must guard by MAC type.

## test/build signals
Successful TXGBE module build validates declarations. Runtime validation includes module detection, GPIO IRQs, link setup, and module EEPROM ethtool requests on AML hardware.
