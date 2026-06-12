# Research: sources/linux/drivers/net/ethernet/hisilicon/hibmcge/hbg_txrx.h

## Purpose
Declares HIBMCGE TX/RX lifecycle and transmit entry points, and provides small inline helpers for frame-size, FIFO-size, FIFO-full, and queue-occupancy calculations.

## Important APIs/Data Structures
Inline helpers are `hbg_spec_max_frame_len`, `hbg_get_spec_fifo_max_num`, `hbg_fifo_is_full`, and `hbg_get_queue_used_num`. Exports `hbg_net_start_xmit`, `hbg_txrx_init`, and `hbg_txrx_uninit`.

## Control Flow
No complex flow. Inline functions choose TX or RX spec fields based on `enum hbg_dir`, compare hardware FIFO use against configured limits, and compute circular queue occupancy with `READ_ONCE`.

## Dependencies
Includes `linux/etherdevice.h` and `hbg_hw.h`, pulling in common driver state and hardware FIFO queries.

## Integration Points
Used by netdev ops, debugfs ring reporting, IRQ/NAPI code, and TX/RX implementation.

## Risks
The helpers encode the assumption that RX maximum frame length is represented by `rx_buf_size`, while TX uses `max_frame_len`. Queue occupancy depends on a nonzero ring length and single-ring circular semantics.

## Test/Build Signals
Build confirms declarations match implementation. Runtime signals are accurate debugfs queue counts and correct queue/FIFO backpressure in TX/RX.
