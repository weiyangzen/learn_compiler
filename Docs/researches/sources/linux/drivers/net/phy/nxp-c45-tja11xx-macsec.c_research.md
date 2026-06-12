# Research: sources/linux/drivers/net/phy/nxp-c45-tja11xx-macsec.c

## Purpose
`nxp-c45-tja11xx-macsec.c` provides MACsec offload support for NXP Clause 45 TJA11xx PHYs. It translates Linux MACsec offload operations into vendor MMD register programming for SecY, RX/TX secure channels, secure associations, keys, packet-number state, statistics, interrupt handling, and a PHY-specific transmit TLV tag.

## Important APIs/data structures
The core state types are `struct nxp_c45_macsec` for global MACsec state and bitmaps, `struct nxp_c45_secy` for per-SecY state, `struct nxp_c45_sa` for RX/TX secure associations, and `struct nxp_c45_sa_regs` for register maps of A/B key slots. The exported integration functions are `nxp_c45_macsec_config_init()`, `nxp_c45_macsec_probe()`, `nxp_c45_macsec_remove()`, and `nxp_c45_handle_macsec_interrupt()`. The `nxp_c45_macsec_ops` table implements the Linux `macsec_ops` callbacks for device open/stop, SecY/RXSC/RXSA/TXSA add/update/delete, stats retrieval, and TX tag insertion.

## Control flow
Probe allocates `priv->macsec`, initializes the SecY list, and installs `phydev->macsec_ops`. Config init enables MACsec and adapter functions, configures the adapter, sets packet-number wrap threshold, and installs an MKA ethertype filter. SecY creation checks address/resource constraints, allocates a hardware TX SC slot, programs SCI/filter/configuration, enables per-SecY IRQs when applicable, and tracks the slot in bitmaps and lists. Device open selects the SecY, enables TX filtering and RX SC behavior, and globally enables MACsec when the first SecY becomes active; stop reverses that and disables global MACsec when no active SecY remains. SA operations allocate software descriptors, choose A/B register banks, program keys and PN/SSCI/SALT, update enable bits, and manage stats. Interrupt handling loops on `MACSEC_EVR`, maps set bits back to SecY IDs, finds the active TX SA, reports PN wrap through MACsec core hooks, and acknowledges events.

## Dependencies
This file depends on `nxp-c45-tja11xx.h` for `struct nxp_c45_phy` and stubs, Linux MACsec core types and `macsec_ops`, phylib MDIO access, list and bitmap helpers, socket buffer helpers, and Ethernet protocol definitions. It is compiled only when MACsec support is enabled through the header stubs and build configuration.

## Integration points
The parent C45 driver calls `nxp_c45_macsec_probe()` after detecting `MACSEC_ABILITY`, `nxp_c45_macsec_config_init()` during PHY configuration, `nxp_c45_handle_macsec_interrupt()` from the shared IRQ handler, and `nxp_c45_macsec_remove()` on removal. Linux MACsec devices interact through `phydev->macsec_ops`. The offload also affects TX path headroom through `mdo_insert_tx_tag()` and its `needed_headroom` declaration.

## Risks
Hardware resources are small: `TX_SC_MAX` is four, so SecY allocation can fail under multi-SCI configurations. Correctness depends on list/bitmap lifetime consistency between MACsec core callbacks and PHY removal. A/B SA register selection and PN/XPN programming are easy to regress because RX and TX banks differ. Some helper reads ignore return values when folding counters into 64-bit values, so MDIO errors can be hidden in stats paths. Global enable uses `MACSEC_CFG_BYPASS` naming that appears inverted, so changes need hardware manual confirmation. Interrupt handling must always acknowledge events to avoid repeated PN-wrap IRQs.

## Test/build signals
Build signals include successful compilation with `CONFIG_MACSEC=y/m` and clean linkage to the parent C45 driver. Runtime signals include MACsec offload registration on MACsec-capable PHYs, successful `ip macsec` SecY/RXSC/RXSA/TXSA add/update/delete flows, packet protection/encryption behavior, MKA frames passing through the configured filter, TX TLV headroom operation, readable MACsec stats, PN wrap interrupt notification, and cleanup without leaked SAs or active hardware filters.
