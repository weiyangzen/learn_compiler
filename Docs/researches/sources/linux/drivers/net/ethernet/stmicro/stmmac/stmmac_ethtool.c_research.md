# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/stmmac_ethtool.c

## Purpose
This file implements the STMMAC ethtool interface. It exposes driver info, register dumps, link settings, ring sizes, pause/WOL/EEE, statistics, self-tests, coalescing, RSS, channel counts, timestamp capabilities, and MAC Merge/FPE configuration and statistics.

## Important APIs/Data Structures
- `stmmac_ethtool_ops` is installed by `stmmac_set_ethtool_ops()`.
- `struct stmmac_stats` maps statistic names to offsets and sizes inside `struct stmmac_priv`.
- `stmmac_gstrings_stats`, `stmmac_mmc`, queue stat string arrays, and safety dump callbacks define the ethtool stats surface.
- `ethtool_rxfh_param`, `ethtool_coalesce`, `ethtool_channels`, `kernel_ethtool_ts_info`, and MM/FPE ethtool structures are supported.

## Control Flow
- Driver info chooses a visible driver name from core type and optionally fills bus info.
- Register dump calls MAC and DMA dump callbacks and copies DMA registers into legacy ethtool layout for non-XGMAC cores.
- Stats collection first dumps safety and MMC stats when supported, updates EEE and debug stats, copies generic stats, folds per-queue/per-CPU IRQ and NAPI stats, then appends per-queue stats.
- Ring, coalesce, RSS, and channel setters validate ranges and call queue/ring reinitialization or hardware RSS programming.
- Timestamp info reports PHC and supported filters when hardware timestamp capabilities are present.
- MM/FPE methods bridge ethtool MM state to STMMAC FPE helpers and MMC FPE counters.

## Dependencies
- Includes `stmmac.h`, `stmmac_fpe.h`, `dwmac_dma.h`, and `dwxgmac2.h`.
- Delegates link, pause, WOL, and EEE to phylink.
- Uses callback wrappers for MAC/DMA/MMC/safety/RSS behavior.

## Integration Points
- Installed on every STMMAC netdev by `stmmac_set_ethtool_ops()`.
- Reads `priv->dma_cap`, `priv->plat`, queue stats, `priv->mmc`, RSS config, PTP clock, and FPE state.
- Calls `stmmac_reinit_ringparam()` and `stmmac_reinit_queues()` for user-requested geometry changes.
- Exposes counters updated by descriptor, DMA, MMC, EST, safety, and FPE code.

## Risks
- Statistic string count and data count must remain exactly aligned across safety, MMC, generic, aggregate, and per-queue stats.
- Per-CPU and per-queue stats require `u64_stats` retry loops for consistency.
- Coalescing conversion depends on the STMMAC clock or reference rate; missing clocks return zero and can reject settings.
- RSS configuration writes software state before hardware programming; callback failure can leave requested state stored but not active.
- MM setters assume FPE support checks are performed where needed; unsupported hardware must return `-EOPNOTSUPP`.

## Test/Build Signals
- Build checks include all `ethtool_ops` signatures for the kernel version.
- Runtime validation uses `ethtool -i`, `-d`, `-S`, `-g/-G`, `-c/-C`, `-l/-L`, `-x/-X`, timestamp info, EEE/WOL/pause commands, and MM/FPE commands.
