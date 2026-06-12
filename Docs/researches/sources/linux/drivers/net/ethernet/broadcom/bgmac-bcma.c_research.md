# Research: sources/linux/drivers/net/ethernet/broadcom/bgmac-bcma.c

## Purpose
This file is the BCMA bus front-end for the Broadcom GMAC Ethernet driver. It discovers GMAC cores on BCMA, derives board and chip-specific configuration, installs BCMA-specific register operations into `struct bgmac`, registers MDIO support when needed, and delegates the common Ethernet implementation to `bgmac.c`.

## Important APIs/Data Structures
- `bgmac_probe()` is the BCMA probe entry point and configures one `struct bgmac` instance.
- `bgmac_remove()` tears down MDIO and common Ethernet resources.
- `bgmac_bcma_driver` registers the BCMA ID table and lifecycle callbacks.
- `bcma_bgmac_read()`, `bcma_bgmac_write()`, `bcma_bgmac_idm_read()`, and `bcma_bgmac_idm_write()` implement bus-specific MMIO operations.
- `bcma_phy_connect()` chooses between device-tree PHY, MDIO PHY, and fixed PHY connection paths.
- `feature_flags` in `struct bgmac` are populated from chip IDs, packages, core revisions, and core units.

## Control Flow
Module initialization registers a BCMA driver. Probe allocates a common `bgmac` object, obtains MAC address from device tree or SPROM, validates common-core availability for BCM4706, selects a PHY address from SPROM, optionally registers a BCMA MDIO bus, rejects unimplemented PCI-host setup, records unsupported switch warnings, computes hardware feature flags, fills the `struct bgmac` operation callbacks, and calls `bgmac_enet_probe()`. Removal unregisters the MDIO bus, removes the common Ethernet device, and clears BCMA driver data.

## Dependencies
- Depends on BCMA core APIs, SPROM data, Broadcom PHY definitions, OF network/MDIO helpers, and phylib.
- Depends on exported common-driver APIs from `bgmac.c`, including `bgmac_alloc()`, `bgmac_enet_probe()`, `bgmac_enet_remove()`, and `bgmac_adjust_link()`.
- Depends on `bgmac-bcma-mdio.c` for `bcma_mdio_mii_register()` and `bcma_mdio_mii_unregister()`.

## Integration Points
- Binds to BCMA GMAC core IDs in `bgmac_bcma_tbl`.
- Shares the same common `bgmac` core implementation as the platform front-end but supplies BCMA-specific register, clock, chipcommon, and PHY hooks.
- Uses SPROM board flags to detect attached switch configurations, though Roboswitch and ADMtek support are only warned as unimplemented.

## Risks
- Feature flag selection is chip/package/revision-specific; wrong flags can alter reset, clock, flow-control, speed, or DMA mask programming in the common driver.
- PCI-host setup is explicitly unsupported and returns `-ENOTSUPP`.
- Probe has multiple early-return and error paths before managed common resources are fully registered; resource ownership must stay aligned with what was initialized.
- MAC and PHY data fall back from device tree to SPROM; invalid SPROM data can block probe or force fixed-link behavior.

## Test/Build Signals
- Build coverage requires BCMA GMAC support and the common `bgmac` objects.
- Runtime probe logs should show PHY address discovery and successful `bgmac_enet_probe()`.
- Validation should include BCMA devices with device-tree PHYs, MDIO PHYs, and fixed-link fallback, plus removal cleanup without leaked MDIO buses.
