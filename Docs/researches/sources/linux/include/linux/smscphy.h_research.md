# Research: sources/linux/include/linux/smscphy.h

## Purpose
Centralizes SMSC/Microchip PHY register definitions and shared helper prototypes for LAN83C185/LAN87xx style PHY drivers, including interrupt, mode/status, tunable, and Wake-on-LAN support.

## Important APIs/Data Structures
Macros define LAN83C185 MII registers, interrupt-source bits, phylib-relevant interrupt masks, energy-detect powerdown bits, and LAN874x WOL MMD registers/filter bits. Declared helpers include `smsc_phy_config_intr()`, `smsc_phy_handle_interrupt()`, `smsc_phy_config_init()`, `lan87xx_read_status()`, tunable get/set helpers, and `smsc_phy_probe()`.

## Control Flow
PHY driver tables use these helpers as lifecycle callbacks: probe, initialize, configure interrupts, handle interrupt status, read link state, and service ethtool tunables. WOL paths program the LAN874x MMD registers during suspend or ethtool configuration.

## Dependencies
Depends on phylib types such as `struct phy_device`, `struct ethtool_tunable`, and `irqreturn_t`, plus bit helpers and MII register access through consuming driver includes.

## Integration Points
SMSC PHY implementations include this header to share register names and common helper declarations. MAC drivers interact with the helpers indirectly through phylib operations.

## Risks
Interrupt mask mistakes can lose link events or create interrupt storms. WOL programming is register-order and MMD-address sensitive. Tunable callbacks must validate user-facing ethtool data.

## Test/Build Signals
Build signals are SMSC PHY and phylib compatibility. Runtime signals include correct link-change interrupts, successful auto-negotiation completion, WOL wake behavior, and sane errno returns from tunable operations.
