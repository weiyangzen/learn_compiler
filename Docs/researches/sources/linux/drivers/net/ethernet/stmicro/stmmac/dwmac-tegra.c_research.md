# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-tegra.c

## Purpose
This file is the NVIDIA Tegra234 MGBE platform driver for stmmac. It adapts the stmmac XGMAC core to Tegra wrapper registers, XPCS/UPHY lane bring-up, clock/reset bulk management, IOMMU stream ID programming, and wrapper interrupt enablement.

## Important APIs/Data Structures
`struct tegra_mgbe` stores device state, bulk clocks, MAC/PCS resets, IOMMU SID, mapped hypervisor/MAC/XPCS register windows, and an optional MDIO bus pointer. `mgbe_uphy_lane_bringup_serdes_up()` and `_down()` are installed as `plat->serdes_powerup` and `plat->serdes_powerdown`. `tegra_mgbe_suspend()` and `tegra_mgbe_resume()` wrap stmmac suspend/resume with Tegra clock/reset and wrapper reprogramming.

## Control Flow
Probe maps named resources (`hypervisor`, `mac`, `xpcs`), fetches the IRQ, obtains the IOMMU stream ID, loads clock names including a legacy `ptp-ref` fallback, enables clocks, resets MAC and PCS, parses stmmac DT platform data, marks the core as XGMAC, enables TSO and PMT, configures MDIO reset requirements, powers the XPCS TX lane, assigns FIFO sizes and SerDes callbacks, enables wrapper interrupts, writes the SID, and finally calls `stmmac_dvr_probe()`. Remove disables clocks and removes stmmac. Suspend calls `stmmac_suspend()`, disables clocks, and asserts MAC reset; resume reverses that and reinitializes wrapper/XPCS state.

## Dependencies
The driver depends on Tegra IOMMU stream ID helpers, platform resource mapping, bulk clocks, resets, polling helpers, OF, and stmmac platform APIs. It assumes the stmmac XGMAC core handles the MAC proper after `stmmac_dvr_probe()`.

## Integration Points
The compatible string is `nvidia,tegra234-mgbe`. Platform data flags select XGMAC, TSO, PMT, and `STMMAC_FLAG_SERDES_UP_AFTER_PHY_LINKUP`. The SerDes callbacks are invoked by stmmac link sequencing, and wrapper SID/interrupt registers are programmed before the common driver starts DMA.

## Risks
Lane bring-up is timing-sensitive and uses multiple poll timeouts; failures leave clocks enabled until the probe error path runs. The clock list contains duplicate `"mac"` entries and a DT compatibility fallback, so clock-name changes can regress old boards. Suspend/resume must reprogram SID and wrapper interrupts because reset/clock loss clears them.

## Test/Build Signals
Build coverage requires Tegra platform support, stmmac, XGMAC support, reset, clock, and IOMMU APIs. Runtime signals include successful Tegra234 DT probe, XPCS TX lane poll completion, SerDes-up after PHY link, wrapper interrupts reaching stmmac, suspend/resume link recovery, IOMMU DMA without faults, and high-throughput TX/RX with TSO enabled.
