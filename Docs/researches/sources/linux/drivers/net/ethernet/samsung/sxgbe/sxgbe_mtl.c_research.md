# Research: sources/linux/drivers/net/ethernet/samsung/sxgbe/sxgbe_mtl.c

## Purpose
- Implements SXGBE MTL operation callbacks for queue scheduling, FIFO sizing, TX queue enablement, RX queue DMA mapping, flow-control thresholds, frame-error/pass controls, and TX/RX threshold or store-and-forward mode programming.
- Provides the `sxgbe_mtl_ops` instance consumed by the main driver.

## Important APIs/Data Structures
- `sxgbe_get_mtl_ops()` returns the static `mtl_ops` callback table.
- `sxgbe_mtl_init()` programs global MTL ETS and receive arbitration algorithm fields.
- `sxgbe_mtl_set_txfifosize()` and `sxgbe_mtl_set_rxfifosize()` encode FIFO sizes in 256-byte units into per-queue operation registers.
- `sxgbe_mtl_enable_txqueue()` and `sxgbe_mtl_disable_txqueue()` toggle per-TX queue enablement.
- `sxgbe_set_tx_mtl_mode()` and `sxgbe_set_rx_mtl_mode()` choose store-and-forward or threshold-control encodings based on byte thresholds.
- `sxgbe_mtl_fc_active()`, `sxgbe_mtl_fc_deactive()`, `sxgbe_mtl_fc_enable()`, `sxgbe_mtl_fep_*()`, and `sxgbe_mtl_fup_*()` update RX queue flow-control and pass/error behavior bits.

## Control Flow
- Main hardware initialization obtains this file's callbacks via `sxgbe_get_mtl_ops()`.
- During open, `sxgbe_init_mtl_engine()` calls FIFO sizing and TX queue enable callbacks for each TX queue.
- `sxgbe_mtl_operation_mode()` in the main driver calls TX/RX mode callbacks to select store-and-forward or threshold mode.
- TX/RX interrupt handlers can bump threshold values and call the mode callbacks again to reduce underflow or receive pressure.
- Close disables TX queues through the `mtl_disable_txqueue` callback.

## Dependencies
- Uses `readl()`/`writel()` MMIO accessors and register offsets from `sxgbe_reg.h`.
- Uses policy constants and callback type definitions from `sxgbe_mtl.h`.
- Relies on the main driver to pass valid queue numbers, FIFO byte counts, and threshold values derived from hardware capabilities or platform settings.

## Integration Points
- The callback table is stored in `priv->hw->mtl` and is invoked only through the SXGBE hardware abstraction in `sxgbe_main.c`.
- Register macros such as `SXGBE_MTL_TXQ_OPMODE_REG(qnum)` and `SXGBE_MTL_RXQ_OPMODE_REG(qnum)` connect this file to the SXGBE register map.
- Flow-control and FEP/FUP helpers are available for future or companion code that needs RX queue policy changes.

## Risks
- FIFO size setters OR the encoded size into existing register contents without clearing previous FIFO-size bits, so repeated reconfiguration can retain stale bits.
- `sxgbe_mtl_init()` compares masked `etsalg` and `raa` values against constants that include both masks and encoded values; invalid or unexpected encodings silently leave previous register state.
- Queue bounds are not checked here; callers must ensure queue numbers are within hardware-supported MTL queue counts.
- Threshold selection is coarse and silently maps values above supported ranges to the largest encoding.

## Test/Build Signals
- Build requires `sxgbe_mtl.h` and `sxgbe_reg.h` definitions to match the callback table and register macros.
- Runtime signals are indirect: successful open enables TX queues, starts traffic, and permits threshold bumping without TX underflow/RX starvation.
- Hardware debug registers or traffic tests should confirm FIFO sizing, store-and-forward/threshold behavior, and RX dynamic DMA mapping when configured.
