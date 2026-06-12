# Research: sources/linux/drivers/net/ethernet/samsung/sxgbe/sxgbe_platform.c

## Purpose
- Provides the platform-bus front end for the Samsung SXGBE driver.
- Parses device-tree platform configuration, maps controller MMIO, obtains IRQ mappings, calls the main SXGBE probe/remove functions, and exposes platform PM wrappers.

## Important APIs/Data Structures
- `sxgbe_probe_config_dt()` fills `struct sxgbe_plat_data` with PHY interface, Ethernet alias bus id, MDIO bus data, and DMA configuration such as PBL and burst map.
- `sxgbe_platform_probe()` maps MMIO with `devm_platform_ioremap_resource()`, allocates platform data for OF devices, invokes `sxgbe_drv_probe()`, maps common/TX/RX/LPI IRQs from the OF node, reads an optional Ethernet address, and stores the netdev as platform driver data.
- `sxgbe_platform_remove()` calls `sxgbe_drv_remove()`.
- PM wrappers delegate suspend/resume/freeze/restore to the main driver's `sxgbe_*` PM entry points when `CONFIG_PM` is enabled.
- `sxgbe_register_platform()` and `sxgbe_unregister_platform()` register/unregister the static platform driver.

## Control Flow
- Module init in `sxgbe_main.c` calls `sxgbe_register_platform()`.
- Platform probe maps registers, builds DT-derived platform data, calls the main driver probe, then maps IRQs in order: common, each TX queue, each RX queue, then LPI.
- On IRQ mapping failure, the probe unwinds IRQ mappings and calls driver removal.
- Remove and PM callbacks retrieve the netdev from device/platform driver data and delegate to main driver helpers.

## Dependencies
- Uses Linux platform, OF, OF IRQ, OF net address, PHY mode, and devm allocation/ioremap APIs.
- Depends on `linux/sxgbe_platform.h` for `struct sxgbe_plat_data`, `struct sxgbe_dma_cfg`, `SXGBE_RESOURCE_NAME`, queue counts, and platform data contracts.
- Depends on main-driver symbols declared through `sxgbe_common.h`: `sxgbe_drv_probe()`, `sxgbe_drv_remove()`, PM helpers, and platform registration.

## Integration Points
- Matches OF compatible string `samsung,sxgbe-v2.0a`.
- Supplies the `plat_dat` and mapped MMIO base that `sxgbe_main.c` uses for all further initialization.
- Populates `priv->irq`, `priv->lpi_irq`, and per-queue `irq_no` fields later used by `sxgbe_open()` to request IRQ handlers.
- Uses `of_get_ethdev_address()` to seed the netdev MAC address before the main driver verifies it.

## Risks
- `struct net_device *ndev = platform_get_drvdata(pdev)` is read before probe sets platform driver data; the late `err_drv_remove` path passes this potentially NULL/stale value to `sxgbe_drv_remove()`.
- IRQ mappings are disposed on error but not explicitly disposed in the normal remove path in this file.
- `sxgbe_probe_config_dt()` only supports OF-created platform data; non-OF devices would reach main probe with `plat_dat == NULL`, which the main driver does not appear to guard consistently.
- The code assumes a fixed IRQ ordering that must match device-tree interrupt layout exactly.

## Test/Build Signals
- Build requires OF helpers when `CONFIG_OF` and PM wrappers when `CONFIG_PM` are enabled.
- Successful probe logs platform driver registration completion and allows the main driver to register a netdev.
- Failure signals include `main dt probe failed`, `main driver probe failed`, `sxgbe common irq parsing failed`, `sxgbe tx irq parsing failed`, `sxgbe rx irq parsing failed`, and `sxgbe lpi irq parsing failed`.
