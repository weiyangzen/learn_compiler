# Research: sources/linux/drivers/net/phy/vitesse.c

## Purpose
This file implements Vitesse PHY drivers for VSC82xx, VSC86xx, and VSC73xx switch-integrated PHY families. It handles RGMII skew, in-band SGMII behavior, downshift tunables, MDI/MDI-X control, vendor initialization sequences, interrupts, and forced-link auto-crossover support.

## Important APIs and data structures
The main registration point is `vsc82xx_driver[]`, containing entries for VSC8234, VSC8244, VSC8572, VSC8601, VSC7385, VSC7388, VSC7395, VSC7398, VSC8662, VSC8221, and VSC8211.

Important helper groups include:

- `vsc824x_config_init()` and `vsc824x_add_skew()` for VSC824x-family auxiliary setup and RGMII-ID skew.
- `vsc8662_inband_caps()` and `vsc8662_config_inband()` for SGMII in-band MAC autonegotiation/bypass.
- `vsc73xx_get_downshift()` and `vsc73xx_set_downshift()` for the ethtool downshift tunable.
- `vsc738x_config_init()` and `vsc739x_config_init()` for hardware-specific vendor sequences.
- `vsc73xx_config_aneg()`, `vsc73xx_mdix_set()`, `vsc73xx_read_status()`, and `vsc73xx_mdix_get()` for MDI/MDI-X handling.
- `vsc82xx_config_intr()` and `vsc82xx_handle_interrupt()` for interrupt mask/status behavior.
- `vsc82x4_config_aneg()` and `vsc82x4_config_autocross_enable()` for forced 10/100 links.

## Control flow
Initialization depends on the matched device. VSC824x writes the auxiliary control/status register and optionally adds both TX and RX RGMII skew for `PHY_INTERFACE_MODE_RGMII_ID`. VSC8601 adds a different RGMII skew bit. VSC738x and VSC739x execute vendor-recommended magic page/register sequences before applying common VSC73xx setup, LEDs, downshift default, and Auto-MDIX default.

Autonegotiation for VSC73xx first applies requested MDIX mode and restarts autoneg, then delegates to generic config. VSC82x4 uses a special forced-link path: for non-autoneg 10/100 it calls `genphy_setup_forced()` and writes extended reserved registers to enable auto-crossover.

Interrupt enable writes family-specific masks; disable reads interrupt status before masking because these PHYs cannot clear interrupts once disabled. The handler reads status, filters by family mask, and triggers the phylib state machine.

## Dependencies
The file depends on phylib, MII and ethtool definitions, bitfield helpers, module infrastructure, and generic PHY helpers for reset, autoneg, and status.

## Integration points
It integrates with phylib through driver callbacks and the MDIO device table. It exposes ethtool downshift support for VSC73xx and in-band mode support for VSC8662. It consumes `phydev->interface`, `phydev->mdix_ctrl`, autoneg state, speed, and driver ID to select hardware behavior.

## Risks
Several initialization paths use undocumented magic register sequences. RGMII skew is only appropriate for `rgmii-id`, and applying it to other modes would be wrong. The interrupt logic is sensitive to family-specific masks and clear ordering. VSC73xx forced MDI-X is approximated by enabling auto configuration because the hardware can only force MDI. The read source showed suspicious brace placement near `vsc73xx_set_tunable()` and `vsc82xx_handle_interrupt()`; build validation should catch any transcription or syntax issues in this source subset.

## Test and build signals
Build signals are successful compilation of all Vitesse driver entries. Runtime signals include correct MDIO matching, RGMII skew only on appropriate modes, interrupt-driven link changes, ethtool downshift get/set with reset, VSC8662 in-band configuration, forced 10/100 crossover behavior, and correct MDIX reporting for VSC73xx.
