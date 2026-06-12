# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/stmmac_platform.h

## Purpose

This header publishes the generic STMMAC platform helper interface to platform wrapper drivers. It centralizes prototypes for device-tree parsing, clock lookup, resource collection, probe/remove helpers, PM operations, and BSP-private-data lookup.

## Important APIs/data structures

Declared APIs include `devm_stmmac_probe_config_dt()`, `stmmac_pltfr_find_clk()`, `stmmac_get_platform_resources()`, `stmmac_pltfr_probe()`, `devm_stmmac_pltfr_probe()`, and `stmmac_pltfr_remove()`. It also exposes `extern const struct dev_pm_ops stmmac_pltfr_pm_ops`.

`get_stmmac_bsp_priv()` is an inline helper that derives `struct stmmac_priv` from the device's `net_device` drvdata and returns `priv->plat->bsp_priv`.

## Control flow

The header itself does not implement probe flow except for `get_stmmac_bsp_priv()`. The intended sequence for users is to collect resources, parse DT into `plat_stmmacenet_data`, optionally customize it, then call one of the platform probe helpers and use `stmmac_pltfr_pm_ops` in the platform driver.

## Dependencies

It includes `stmmac.h`, so consumers inherit STMMAC core types, platform device declarations through included headers, `struct stmmac_resources`, and `struct plat_stmmacenet_data`.

## Integration points

This header is the contract between generic platform support and SoC-specific STMMAC wrapper drivers. It lets wrapper drivers share common device-tree parsing while still injecting BSP-private data and callbacks.

## Risks

`get_stmmac_bsp_priv()` assumes `dev_get_drvdata(dev)` is a valid `net_device` and that private data has been fully initialized. It should only be used after the common driver probe has bound the netdev to the device. The header does not enforce managed versus unmanaged remove symmetry; users must pair helper choices correctly.

## Test/build signals

Compile coverage comes from wrapper drivers including this header. Runtime validation is indirect: correct resource parsing, probe/remove pairing, and PM callback wiring through the definitions in `stmmac_platform.c`.
