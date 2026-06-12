# Research: sources/linux/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_tx.c

## Purpose
`mlxbf_gige_tx.c` implements transmit queue setup, teardown, completion handling, ring-space accounting, WQE pointer advancement, and the netdev `ndo_start_xmit` path for BlueField Gigabit Ethernet.

## Important APIs And Data Structures
- `mlxbf_gige_tx_init()` and `mlxbf_gige_tx_deinit()` allocate/free coherent TX WQE memory and TX completion-count memory.
- `mlxbf_gige_handle_tx_complete()` consumes hardware TX completions, updates stats, unmaps DMA buffers, frees SKBs, and wakes the netdev queue.
- `mlxbf_gige_start_xmit()` builds TX WQEs and rings the hardware producer index.
- `priv->tx_wqe_base`, `priv->tx_wqe_next`, `priv->tx_cc`, `priv->tx_skb[]`, `priv->tx_pi`, and `priv->prev_tx_ci` are the core TX state.

## Control Flow
TX initialization allocates the WQE ring, writes its DMA base to hardware, allocates the completion counter, writes its DMA address, programs queue size, and resets producer/consumer indexes. Start-xmit linearizes oversized/nonlinear SKBs, checks whether the payload crosses a 4 KB DMA page, optionally copies into a newly allocated aligned SKB, maps the buffer for DMA, writes the buffer address and packet length into the current WQE, stores the SKB in the ring, increments `tx_pi`, uses barriers for visibility, and writes the producer index to hardware. If the ring has no spare slot, it stops the netdev queue.

Completion handling reads hardware TX status and consumer index, walks from previous consumer to current consumer with wrap support, updates packet/byte stats, unmaps each DMA buffer, consumes each SKB, clears the ring slot, and wakes the queue if entries became available.

## Dependencies
- SKB, DMA mapping, spinlock, and netdev queue APIs.
- `mlxbf_gige_alloc_skb()` for TX bounce buffers that satisfy DMA boundary limits.
- TX register offsets and WQE bit definitions from `mlxbf_gige_regs.h` and `mlxbf_gige.h`.

## Integration Points
- `mlxbf_gige_main.c` installs `mlxbf_gige_start_xmit()` in netdev ops and calls TX init/deinit during open/stop.
- `mlxbf_gige_rx.c` calls TX completion handling from NAPI polling.
- Ettool stats expose TX error and FIFO-full counters updated here and in interrupts.

## Risks
- Ring full/empty accounting intentionally leaves one slot unused; changes can make full and empty indistinguishable.
- DMA boundary handling is hardware critical; SKBs crossing a 4 KB page must be bounced correctly.
- Completion wrap uses 16-bit counters and must handle hardware wrap from `0xffff` to `0`.
- Memory barriers and spinlock scope protect producer/consumer state across TX and NAPI contexts.

## Test/Build Signals
- Runtime signals include TX packet/byte stats, queue stop/wake behavior, successful traffic under wraparound, and absence of DMA mapping leaks.
- Tests should cover small frames, large/nonlinear SKBs, 4 KB boundary crossings, ring-full backpressure, and repeated open/close.
- Build coverage comes from the composite driver resolving netdev xmit and TX lifecycle symbols.
