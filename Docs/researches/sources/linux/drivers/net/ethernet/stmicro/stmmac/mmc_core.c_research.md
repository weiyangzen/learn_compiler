# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/mmc_core.c

## Purpose
This file implements MMC counter operations for DWMAC/GMAC and DWXGMAC cores. It masks MMC interrupts, configures counter control bits, reads many hardware counter registers, and accumulates them into `struct stmmac_counters`.

## Important APIs/Data Structures
- `dwmac_mmc_ops` handles classic GMAC 32-bit counter registers.
- `dwxgmac_mmc_ops` handles XGMAC counter layouts, including paired low/high 64-bit registers.
- `dwxgmac_read_mmc_reg()` reads 64-bit XGMAC counters and saturates to `~0U` if the value exceeds a 32-bit destination.
- `struct stmmac_counters` is the destination accumulator.

## Control Flow
- `*_ctrl()` reads MMC control, ORs requested control mode bits, and writes the result.
- `*_intr_all_mask()` masks or disables RX/TX/IP checksum/FPE MMC interrupts according to core type.
- Read functions traverse the fixed register layout and add current hardware values to software accumulators because counters are normally reset on read.
- XGMAC reads use helper-based 64-bit reads for most counters and direct 32-bit reads for some LPI/FPE/status counters.

## Dependencies
- Includes `hwif.h` for `struct stmmac_mmc_ops` and `mmc.h` for counters and offsets.
- Uses `readl`/`writel` MMIO helpers and kernel bit masks.
- Consumed through `stmmac_mmc_*` callbacks in ethtool and driver stats paths.

## Integration Points
- `hwif.c` selects `dwmac_mmc_ops` or `dwxgmac_mmc_ops` per hardware generation.
- `stmmac_ethtool.c` calls `stmmac_mmc_read()` before exporting MMC stats and MM/FPE stats.
- FPE, stream-gate, LPI, protocol, and frame-size counters share the same read surface.

## Risks
- Register offsets differ significantly between GMAC and XGMAC; using the wrong ops table returns invalid stats.
- XGMAC helper saturates 64-bit hardware values into 32-bit software fields, losing precise large counts.
- Some XGMAC RX CRC counter reads appear duplicated, which may double-count depending on reset-on-read semantics.
- Counter reset-on-read behavior means any extra reads affect later ethtool output.

## Test/Build Signals
- Build should link both `dwmac_mmc_ops` and `dwxgmac_mmc_ops`.
- Runtime validation uses `ethtool -S`, pause/LPI/FPE traffic, protocol traffic, and checking counters monotonically accumulate between reads.
