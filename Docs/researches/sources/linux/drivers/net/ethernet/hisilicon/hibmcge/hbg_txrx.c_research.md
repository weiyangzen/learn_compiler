# Research: sources/linux/drivers/net/ethernet/hisilicon/hibmcge/hbg_txrx.c

## Purpose
Implements the HIBMCGE packet data path: TX skb submission/recycling, RX buffer provisioning and packet receive, DMA/page-pool management, NAPI pollers, and ring allocation/teardown.

## Important APIs/Data Structures
Exports `hbg_net_start_xmit`, `hbg_txrx_init`, and `hbg_txrx_uninit`. Uses `struct hbg_ring`, `struct hbg_buffer`, `struct hbg_tx_desc`, `struct hbg_rx_desc`, queue pointer macros, page pool APIs, and the `hbg_rx_desc` tracepoint.

## Control Flow
TX validates frame length, maybe stops the queue based on ring space, maps skb data, writes a TX descriptor with checksum flags and completion state DMA address, advances `ntu`, and accounts software TX stats. TX NAPI polls completed buffers by checking hardware-cleared state, unmaps/frees skb resources, advances `ntc`, wakes the queue, and re-enables TX IRQ. RX initializes a larger ring, creates a page pool, fills hardware RX FIFO with page fragments, polls descriptors written at the page head, builds recyclable skbs, validates length/port/drop/L2/L3/L4 metadata, updates protocol stats, submits packets to GRO, refills buffers, and re-enables RX IRQ.

## Dependencies
Depends on DMA mapping, page pool, NAPI, netdev queue helpers, HIBMCGE register/descriptor masks, hardware FIFO/descriptor APIs, and tracepoint generation.

## Integration Points
Called from netdev open/stop in `hbg_main.c`; scheduled by IRQ handlers in `hbg_irq.c`; stats feed ethtool, debugfs, and diagnostics.

## Risks
Memory barriers between xmit and TX recycle are essential. RX page layout assumes descriptor and packet head sizes match hardware. `hbg_ring_uninit` clears `ring->priv` after freeing coherent memory, so teardown ordering must not access it later. Error-code handling deliberately keeps checksum-failed packets but drops structural errors.

## Test/Build Signals
Runtime signals include packets transmitted/received, NAPI completions, GRO delivery, queue stop/wake behavior, page-pool recycling, tracepoint descriptor output, and absence of DMA mapping errors.
