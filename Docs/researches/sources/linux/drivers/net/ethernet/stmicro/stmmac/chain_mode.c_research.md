# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/chain_mode.c

## Purpose
This file implements STMMAC descriptor management for chained DMA mode, including jumbo frame splitting and descriptor link maintenance.

## Important APIs/Data Structures
The exported object is `chain_mode_ops`, a `struct stmmac_mode_ops` instance with `.init`, `.is_jumbo_frm`, `.jumbo_frm`, `.refill_desc3`, and `.clean_desc3`. It operates on `struct stmmac_tx_queue`, `struct stmmac_rx_queue`, `struct stmmac_priv`, `struct dma_desc`, and `struct dma_extended_desc`.

## Control Flow
`init_dma_chain` initializes each descriptor's next pointer in `des3`, wrapping the final descriptor back to the ring head. `is_jumbo_frm` decides whether a linear SKB exceeds the normal or enhanced descriptor buffer limit. `jumbo_frm` maps the linear SKB data across multiple chained TX descriptors, prepares each descriptor, and records DMA metadata while delaying the final ownership handoff semantics to the common TX path. `refill_desc3` and `clean_desc3` repair `des3` after timestamp-capable hardware overwrites it.

## Dependencies
The file depends on core STMMAC private queue structures and helpers from `stmmac.h`, descriptor definitions, DMA mapping APIs, buffer size constants from `common.h`, and `stmmac_prepare_tx_desc`.

## Integration Points
The STMMAC core selects `chain_mode_ops` when configured for chained descriptor mode. TX uses `jumbo_frm` for oversized linear payloads, RX refill uses `refill_desc3`, and TX clean uses `clean_desc3` to preserve explicit chaining under timestamping.

## Risks
DMA mapping failures inside `jumbo_frm` return `-1` after earlier fragments may already be mapped, so callers must unwind correctly. `init_dma_chain` truncates DMA addresses to 32 bits in `des3`, which is correct only for hardware modes that expect that layout. The `clean_desc3` arithmetic appears sensitive because it multiplies after adding `tx_q->dma_tx_phy`; this deserves build/runtime scrutiny. Timestamp overwrite repair applies only to non-extended descriptors.

## Test/Build Signals
Build coverage comes through `CONFIG_STMMAC_ETH`. Runtime tests should cover chained RX/TX setup, jumbo TX above 2 KiB and 8 KiB thresholds, DMA mapping failure injection, hardware timestamp RX/TX with chained descriptors, and descriptor wraparound at the final entry.
