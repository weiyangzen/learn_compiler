# Research: sources/linux/drivers/net/phy/smsc.c

## Purpose
This file implements the SMSC/Microchip LAN83C185, LAN8187, LAN8700, LAN8710/LAN8720, LAN8740, and LAN8742 PHY drivers. It provides common interrupt handling, reset behavior, Energy Detect Power-Down handling, MDI/MDI-X configuration, ethtool stats/tunables, optional reference-clock enablement, and LAN874x Wake-on-LAN support.

## Important APIs and data structures
`struct smsc_phy_priv` stores EDPD enable state, whether the user explicitly set EDPD mode, the maximum wait time for energy detection, and whether the single LAN874x pattern filter is currently used for ARP.

`struct smsc_hw_stat` and `smsc_hw_stats[]` define the exposed hardware statistic `phy_symbol_errors`.

Exported helpers include `smsc_phy_config_intr()`, `smsc_phy_handle_interrupt()`, `smsc_phy_config_init()`, `lan87xx_read_status()`, `smsc_phy_get_tunable()`, `smsc_phy_set_tunable()`, and `smsc_phy_probe()`. The driver table maps these helpers across seven PHY variants.

## Control flow
Probe allocates private state, enables EDPD by default with a 640 ms max wait, honors `smsc,disable-energy-detect`, stores `phydev->priv`, and optionally enables a 50 MHz reference clock.

Initialization disables EDPD automatically in interrupt mode unless the user explicitly selected it, then writes the EDPD bit. LAN87xx initialization also forces a known Auto-MDIX default. LAN874x initialization configures the nPME pin and PME self-clear behavior before common EDPD setup.

Interrupt configuration acknowledges pending status and enables or disables `MII_LAN83C185_ISF_INT_PHYLIB_EVENTS`. The threaded handler reads the interrupt status, ignores unrelated events, calls `phy_error()` on relevant read failures, and triggers the phylib state machine.

LAN87xx status first calls `genphy_read_status()`. If the link is down and EDPD polling workaround is enabled, it temporarily disables EDPD, waits for ENERGYON up to the configured window, then re-enables EDPD.

Wake-on-LAN on LAN874x reads and writes PCS MMD WOL registers. It supports unicast, broadcast, magic, ARP, and multicast wake options, but ARP and multicast share one pattern filter and cannot be enabled together.

## Dependencies
The file depends on phylib, MII/SMSC PHY register definitions from `linux/smscphy.h`, ethtool tunable/WoL/stat APIs, optional clocks, device properties, CRC16/bit reversal helpers, and Ethernet device address helpers.

## Integration points
It integrates with phylib through `smsc_phy_driver[]` and the MDIO device table. It integrates with ethtool through statistics, `ETHTOOL_PHY_EDPD`, and Wake-on-LAN callbacks. Device-tree or firmware properties control EDPD disabling and optional clock acquisition.

## Risks
EDPD and interrupts interact poorly, so enabling EDPD in interrupt mode can cause missed link changes unless explicitly requested. The LAN87xx polling workaround adds delays to down-link status reads. LAN874x has only one pattern filter for ARP or multicast. Some Wake-on-LAN paths assume an attached net device and valid MAC address when programming unicast or magic wake. Reset behavior changes power-down strap state before reset, which is hardware-specific.

## Test and build signals
Build signals are successful compilation with phylib, clock, ethtool, and SMSC PHY register headers. Runtime signals include correct probe of each MDIO ID, interrupt-driven link changes, ethtool stat output, EDPD tunable get/set behavior in polling mode, stable cable plug detection while EDPD is enabled, reference-clock acquisition, and LAN874x WoL wake for supported packet types.
