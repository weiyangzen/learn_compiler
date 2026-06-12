# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/ring_mode.c

## Purpose
This file implements descriptor ring-mode helpers for STMMAC normal/enhanced descriptors. It handles jumbo frame segmentation in ring mode, descriptor third-word buffer setup, descriptor cleanup, and 16 KiB buffer sizing decisions.

## Important APIs/Data Structures
- `ring_mode_ops` exports the `stmmac_mode_ops` table for ring mode.
- `struct stmmac_tx_queue` provides TX descriptor rings, DMA tracking arrays, current index, and private driver state.
- `struct stmmac_rx_queue` supplies RX refill context and DMA buffer size.
- `struct sk_buff` is mapped into one or two descriptors for jumbo TX.

## Control Flow
- `is_jumbo_frm()` treats frames at least 4 KiB as jumbo.
- `jumbo_frm()` maps skb head data, fills descriptor buffer addresses, splits frames larger than 8 KiB, prepares descriptors, and advances `cur_tx`.
- `init_desc3()` and `refill_desc3()` populate `des3` as a second buffer pointer for 16 KiB RX buffers.
- `clean_desc3()` clears `des3` when it was used for jumbo TX or non-extended timestamping.
- `set_16kib_bfsize()` chooses 16 KiB buffers only for MTUs above 8 KiB.

## Dependencies
- Includes `stmmac.h`.
- Calls `dma_map_single()`, `dma_mapping_error()`, `stmmac_prepare_tx_desc()`, and ring index macros.
- Depends on descriptor implementations to interpret `des2`/`des3` consistently for ring mode.

## Integration Points
- `hwif.c` assigns `ring_mode_ops` when ring mode is selected for older descriptor formats.
- TX and RX ring management code uses these callbacks through `stmmac_mode_ops`.
- Descriptor ops from `norm_desc.c` or `enh_desc.c` finalize the descriptor control bits after ring-mode buffer address assignment.

## Risks
- DMA mapping failure after a previous segment was mapped can leave cleanup requirements to the caller.
- `des3` has multiple meanings: second buffer pointer, jumbo TX pointer, or timestamp word, so cleanup conditions must match descriptor mode and timestamp configuration.
- Jumbo segmentation assumes skb head length and buffer constants match descriptor hardware limits.

## Test/Build Signals
- Build should resolve `ring_mode_ops` for hardware interface selection.
- Runtime validation includes jumbo MTU TX/RX, 16 KiB RX buffer refill, timestamp TX cleanup, and DMA mapping error handling.
