# Research: sources/linux/drivers/pmdomain/imx/gpc.c

## Purpose
This file implements the legacy i.MX6 GPC/PGC power-domain driver. It models ARM, PU, display, and PCI power domains, controls PGC power-up/down requests through regmap, handles regulators and reset clocks, supports old and child-node device-tree bindings, and registers generic PM-domain providers.

## Important APIs/Data Structures
The main structure is `struct imx_pm_domain`, embedding `struct generic_pm_domain` plus regmap, optional regulator, reset-propagation clocks, register offsets, counter bit positions, and IPG clock rate. `struct imx_gpc_dt_data` describes SoC-specific domain count and errata flags.

Key callbacks are `imx6_pm_domain_power_on`, `imx6_pm_domain_power_off`, `imx_pgc_power_domain_probe`, `imx_pgc_power_domain_remove`, `imx_gpc_old_dt_init`, `imx_gpc_probe`, and `imx_gpc_remove`. Static domain data in `imx_gpc_domains` defines ARM, PU, DISPLAY, and PCI genpds.

## Control Flow
Power-on enables the optional regulator, enables reset clocks, requests PGC power-up through `GPC_CNTR`, polls until the request bit clears, delays for reset propagation, then disables reset clocks. Power-off reads configured isolation delays, sets the PGC gate bit, requests power-down, waits enough IPG cycles, and disables the regulator.

The top-level probe maps GPC registers, creates a regmap, applies SoC errata flags, then either initializes the old onecell binding or creates child platform devices for each `pgc` child node. The child-domain probe parses optional supply and clocks, powers the domain on initially, calls `pm_genpd_init`, and registers a simple OF provider for the child node.

## Dependencies
The driver depends on MMIO regmap, platform devices, device tree, clocks, regulators, delays, generic PM domains, and `CONFIG_HAVE_IMX_GPC` build selection. It uses compatible-specific data for `fsl,imx6q-gpc`, `fsl,imx6qp-gpc`, `fsl,imx6sl-gpc`, and `fsl,imx6sx-gpc`.

## Integration Points
Consumers reference the registered PM domains through DT `power-domains`. The old binding exposes a onecell provider from the top-level GPC node, while the newer binding exposes simple providers from child PGC nodes. Runtime PM decisions and system sleep use the generic PM-domain callbacks wired by `pm_genpd_init`.

## Risks
The old binding uses static global domain objects, so probe/remove and errata flag changes are not isolated per instance. Clock handling has a fixed `GPC_CLK_MAX` of seven clocks. Errata handling changes runtime power-down policy: ERR009619 keeps PU on during runtime PM and ERR006287 keeps DISPLAY always on. Child platform devices copy static domain templates, so any missing `reg` validation or duplicate child index can create confusing state. This source snapshot visibly contains duplicate `.name = "PU"` text, which is a build-quality risk in the corpus.

## Test/Build Signals
Build with `CONFIG_HAVE_IMX_GPC` and generic PM domains. Runtime tests should cover old and new DT bindings, PU regulator and clock acquisition, power-up timeout handling, isolation-delay wait calculation, errata-compatible behavior, provider removal, and device attach by DT phandle for each valid domain index.
