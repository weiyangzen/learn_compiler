# Research: sources/linux/drivers/net/wireless/broadcom/b43legacy/pio.c

## Purpose
This file implements programmed-I/O transmit and receive support for b43legacy devices when DMA is unavailable or disabled. It creates PIO queues, writes TX headers and frame data into device FIFOs, handles TX status cookies, receives frames/status from PIO RX queues, and freezes or resumes software/hardware queueing.

## Important APIs/Data Structures
The public API is `b43legacy_pio_init`, `b43legacy_pio_free`, `b43legacy_pio_tx`, `b43legacy_pio_handle_txstatus`, `b43legacy_pio_rx`, `b43legacy_pio_tx_suspend`, `b43legacy_pio_tx_resume`, `b43legacy_pio_freeze_txqueues`, and `b43legacy_pio_thaw_txqueues`. Core structures are `struct b43legacy_pioqueue` and `struct b43legacy_pio_txpacket`, with `txfree`, `txqueue`, and `txrunning` lists plus a tasklet for deferred transmit.

## Control Flow
Initialization allocates four PIO queues, reads device FIFO sizes, applies old-core workarounds, initializes TX packet caches, and enables a workaround interrupt on early revisions. `b43legacy_pio_tx` takes a cached packet from `txfree`, attaches the skb, queues it, and schedules the tasklet. The tasklet checks freeze/suspend state, writes packets while device FIFO space is available, and moves posted packets to `txrunning`. TX status parses the cookie back to queue/cache index, updates mac80211 retry status, returns the skb through `ieee80211_tx_status_irqsafe`, and frees the cache entry. RX polls readiness, reads the firmware preamble and payload, handles hardware TX status on PIO4, and passes normal frames to `b43legacy_rx`.

## Dependencies
The implementation depends on `xmit.c` for TX header generation and RX/status parsing, b43legacy MMIO helpers, mac80211 skb control blocks, tasklets, spinlocks, lists, skbuff allocation/freeing, and power-saving helpers from `phy.c`.

## Integration Points
Main b43legacy TX paths call PIO functions when `b43legacy_using_pio()` is true; otherwise they use DMA. Interrupt handling feeds RX queues and TX statuses here. The generated TX cookies let `xmit.c` and the firmware route completion back to the cached skb.

## Risks
Queue accounting must stay exact or the code can overrun device FIFO space or leak skbs. Old-core byte-order/write-order workarounds are delicate. RX error handling performs dummy reads for some queues. The source snapshot contains duplicated declarations in `b43legacy_pio_rx`, which is a build risk if not already addressed elsewhere.

## Test/Build Signals
Build with `CONFIG_B43LEGACY_PIO`. Runtime tests should cover PIO probe, TX completion/retry reporting, `-ENOKEY` packet drops, RX data and PIO4 TX status reception, queue freeze/thaw, suspend/resume, and operation on pre-revision-3 cores.
