# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/stmmac_platform.c

## Purpose

This file is the generic platform-bus support layer for STMMAC. It parses device-tree configuration, acquires platform resources, provides managed and unmanaged probe helpers for wrapper drivers, and implements platform runtime/system PM clock handling.

## Important APIs/data structures

The exported APIs are `devm_stmmac_probe_config_dt()`, `stmmac_pltfr_find_clk()`, `stmmac_get_platform_resources()`, `stmmac_pltfr_probe()`, `devm_stmmac_pltfr_probe()`, `stmmac_pltfr_remove()`, and `stmmac_pltfr_pm_ops`.

Important configured data includes `plat_stmmacenet_data`, `stmmac_dma_cfg`, `stmmac_axi`, MDIO bus data, MTL RX/TX queue arrays, clocks, reset controls, and `stmmac_resources`.

## Control flow

Under `CONFIG_OF`, `stmmac_probe_config_dt()` allocates platform data, reads MAC address, PHY mode, optional `mac-mode`, PHY node, max speed, bus ID, CSR clock setting, deprecated PHY address, MDIO description, FIFO sizes, DMA mode flags, core type compatibility, DMA burst settings, AXI config, MTL queue config, clocks, PTP reference clock, and reset controls. Its devres wrapper registers cleanup that disables clocks and drops OF node references.

`stmmac_get_platform_resources()` collects named IRQs (`macirq`, optional `eth_wake_irq`, optional `sfty`), maps MMIO resource 0, and reads optional per-TX/RX queue IRQ arrays. `stmmac_pltfr_probe()` installs default platform suspend/resume wrappers around platform init/exit callbacks, then calls `stmmac_dvr_probe()`.

PM flow disables/enables bus clocks during runtime suspend/resume and coordinates noirq suspend/resume with WoL and the PTP reference clock.

## Dependencies

The file depends on platform device, PM runtime, module, I/O, OF, OF net, OF MDIO, clock, reset, and STMMAC core declarations. Device-tree parsing assumes STMMAC binding properties for clocks, AXI, MTL queues, MDIO, DMA, FIFO sizes, and compatible strings.

## Integration points

Wrapper platform drivers use this file to avoid duplicating common DT/resource parsing. The output is the common `plat_stmmacenet_data` plus `stmmac_resources` consumed by `stmmac_dvr_probe()`. Platform-specific `init`, `exit`, `clks_config`, and `bsp_priv` callbacks are preserved and invoked through this layer.

## Risks

DT parsing has many fallback and legacy paths, including deprecated MDIO assumptions and deprecated `snps,phy-addr`. Queue configuration requires child-node counts to match requested queue counts. Clock acquisition treats the CSR clock as optional for most compatibles but still prepares it when present. Error paths must release OF node references and disable prepared clocks; the devres wrapper handles this for managed users.

## Test/build signals

Build signals include both `CONFIG_OF` and non-OF stubs compiling. Runtime signals include successful resource acquisition, no `Not all RX/TX queues were configured` errors, valid IRQ mapping, successful clock/reset acquisition, and successful wrapper-driver handoff through `stmmac_dvr_probe()`. PM testing should cover runtime suspend/resume and noirq suspend/resume with and without WoL.
