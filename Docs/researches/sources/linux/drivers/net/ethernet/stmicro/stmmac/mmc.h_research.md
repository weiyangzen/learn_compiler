# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/mmc.h

## Purpose
This header defines MAC Management Counter control bits, per-core MMC base offsets, and the shared `struct stmmac_counters` accumulator used for GMAC and XGMAC hardware statistics.

## Important APIs/Data Structures
- MMC control bits include counter reset, stop rollover, reset-on-read, freeze, preset, and half/full preset.
- `MMC_GMAC4_OFFSET`, `MMC_GMAC3_X_OFFSET`, and `MMC_XGMAC_OFFSET` identify where the MMC block lives for different cores.
- `struct stmmac_counters` stores TX, RX, protocol, LPI, stream-gate filter, and FPE/MM counters exposed through ethtool.
- Externs declare `dwmac_mmc_ops` and `dwxgmac_mmc_ops`.

## Control Flow
This file has no executable control flow. It defines the data surface that `mmc_core.c` fills and that ethtool reads.

## Dependencies
- Used by `mmc_core.c`, `hwif.c`, and `stmmac_ethtool.c`.
- Depends on `struct stmmac_mmc_ops` declaration in `hwif.h` for the extern operation tables.

## Integration Points
- `hwif.c` assigns the correct MMC operations and base offsets into `priv->mmcaddr`.
- `stmmac_ethtool.c` maps every counter field into ethtool statistic strings and MM statistics.
- FPE support uses the FPE-related counters in the same structure.

## Risks
- Field ordering is consumed by ethtool offset tables; renames or removals must be synchronized with `stmmac_ethtool.c`.
- Counters are `unsigned int`, while XGMAC hardware counters can be 64-bit; `mmc_core.c` saturates large reads to fit.
- Adding hardware counters without ethtool strings makes them invisible to users.

## Test/Build Signals
- Build checks are tied to `mmc_core.c` and ethtool field offsets.
- Runtime signals include nonzero ethtool `-S` MMC counters, FPE MM statistics, and reset-on-read accumulation behavior.
