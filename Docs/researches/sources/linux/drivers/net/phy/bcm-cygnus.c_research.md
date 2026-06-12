# Research: sources/linux/drivers/net/phy/bcm-cygnus.c

## Purpose

This file implements Broadcom Cygnus and Omega internal PHY support. It applies analog front-end workarounds, configures interrupts and power features, exposes Omega downshift tunables and statistics, and registers the two internal PHY driver entries.

## Important APIs/Data Structures

- `struct bcm_omega_phy_priv` stores the statistics shadow array used by shared Broadcom helpers.
- `bcm_cygnus_afe_config()` programs Cygnus-specific AFE registers through helper-library misc and expansion access.
- `bcm_cygnus_config_init()` masks interrupts, unmasks link/speed/duplex events, applies AFE config, enables EEE, and enables APD.
- `bcm_omega_config_init()` applies revision-specific 28nm AFE config, controls EEE based on downshift state, and enables APD.
- `bcm_cygnus_phy_driver[]` registers `PHY_ID_BCM_CYGNUS` and `PHY_ID_BCM_OMEGA`.

## Control Flow

Cygnus initialization programs interrupt masks first, then AFE, EEE, and APD. Resume repeats config init and restarts autonegotiation. Omega initialization logs revision, performs a dummy read workaround, applies AFE config for revision 0, reads downshift, enables EEE only when downshift is disabled, and enables APD with DLL powerdown. Omega tunable set updates downshift, adjusts EEE, and restarts autonegotiation.

## Dependencies

The driver depends on `bcm-phy-lib.h`, Broadcom register definitions from `<linux/brcmphy.h>`, phylib, netdevice headers, and generic PHY helpers.

## Integration Points

`CONFIG_BCM_CYGNUS_PHY` selects `BCM_NET_PHYLIB`, which supplies interrupt, EEE, APD, stats, downshift, and AFE helpers. The Cygnus entry uses shared interrupt callbacks, while Omega uses shared stats and tunable helpers.

## Risks

AFE programming is revision and SoC specific; wrong sequences can impair analog performance. Omega EEE is intentionally disabled when downshift is active because the combination can prevent link-up. Resume must reapply workarounds because suspend/reset loses configuration.

## Test/Build Signals

Build signal is `CONFIG_BCM_CYGNUS_PHY` producing `bcm-cygnus.o` and linking `bcm-phy-lib.o`. Runtime signals include successful matching for Cygnus/Omega IDs, revision logging once for Omega, ethtool downshift tunable behavior, stats allocation, and link recovery after suspend/resume.
