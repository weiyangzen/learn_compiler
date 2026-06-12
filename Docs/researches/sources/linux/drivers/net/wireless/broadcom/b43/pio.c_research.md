# Research: sources/linux/drivers/net/wireless/broadcom/b43/pio.c

## Purpose

`pio.c` implements Programmed I/O data transfer for the b43 wireless driver. It initializes PIO TX/RX queues, writes TX frames into device FIFOs, reads RX frames out of PIO FIFOs, handles TX status completion, manages queue pressure against mac80211 queues, and suspends/resumes PIO transmission.

PIO is an alternative transport path to DMA. The file is responsible for queue-local accounting and for bridging mac80211 `sk_buff` traffic with the b43 hardware register interface.

## Important APIs/Data Structures

- Public functions defined here:
  - `b43_pio_init()` allocates and initializes five TX queues and one RX queue.
  - `b43_pio_free()` tears down queues and frees pending TX skbs.
  - `b43_pio_tx()` selects a queue and submits one skb for transmission.
  - `b43_pio_handle_txstatus()` consumes firmware TX status, completes the skb, restores queue capacity, and wakes stopped queues.
  - `b43_pio_rx()` drains available RX frames from a PIO RX queue.
  - `b43_pio_tx_suspend()` and `b43_pio_tx_resume()` set or clear suspend request bits on all TX queues.
- Internal helpers:
  - `generate_cookie()` encodes queue index and packet slot index into a nonzero TX cookie.
  - `parse_cookie()` decodes a TX status cookie back to a `struct b43_pio_txqueue` and `struct b43_pio_txpacket`.
  - `index_to_pioqueue_base()`, `pio_txqueue_offset()`, and `pio_rxqueue_offset()` derive MMIO bases for pre-rev11 and rev11+ cores.
  - `b43_setup_pioqueue_tx()` and `b43_setup_pioqueue_rx()` allocate queue objects and configure buffer sizes/direct FIFO RX.
  - `pio_tx_frame_*()` and `tx_write_*_queue()` write TX headers and payloads using 16-bit queues for core revisions below 8 and 32-bit queues for revision 8 and later.
  - `pio_rx_frame()` reads one RX frame, validates length/FCS state, allocates an skb, copies aligned and tail bytes, and passes it to `b43_rx()`.
- Uses `struct b43_pio_txqueue`, `struct b43_pio_rxqueue`, and `struct b43_pio_txpacket` from `pio.h`.

## Control Flow

Initialization:

1. `b43_pio_init()` clears big-endian MAC control behavior and resets RX padding shared-memory state.
2. It creates TX queues for AC_BK, AC_BE, AC_VI, AC_VO, and multicast, then creates RX queue 0.
3. TX queue setup allocates packet metadata slots, initializes a free-list, stores MMIO base/revision, and computes queue buffer size.
4. RX queue setup allocates state and enables direct FIFO RX through the DMA helper.

Transmit:

1. `b43_pio_tx()` chooses multicast queue for `IEEE80211_TX_CTL_SEND_AFTER_DTIM`; otherwise it maps mac80211 queue priority to a PIO access category.
2. It computes total hardware FIFO usage as TX header size plus skb length rounded to 4 bytes.
3. Oversized frames and exhausted packet slots fail; insufficient FIFO space stops the corresponding mac80211 queue and returns busy.
4. `pio_tx_frame()` reserves a packet slot, creates a firmware TX header with a PIO cookie, writes multicast cookie shared memory when needed, stores the skb, writes header and payload to hardware, removes the slot from the free-list, and updates queue accounting.
5. If hardware space or slots are now too low, the mac80211 queue is stopped until TX status arrives.

TX completion:

1. `b43_pio_handle_txstatus()` decodes the cookie.
2. It fills mac80211 TX status, subtracts the rounded frame usage from `buffer_used`, increments `free_packet_slots`, reports the skb, clears the slot, and returns the packet metadata to the free-list.
3. If the queue was stopped, it wakes the remembered mac80211 priority.

Receive:

1. `b43_pio_rx()` repeatedly calls `pio_rx_frame()` until no frame is ready or a safety counter trips.
2. `pio_rx_frame()` checks `FRAMERDY`, acknowledges it, waits briefly for `DATARDY`, reads the firmware RX header, validates frame length and FCS policy, allocates an skb with expected padding, reads aligned payload data plus tail bytes, and hands the frame to `b43_rx()`.
3. Error paths log a debug message and acknowledge `DATARDY` so the queue can continue.

Suspend/resume:

1. Suspend forces awake power-saving state, then sets `SUSPREQ` on all TX queues.
2. Resume clears `SUSPREQ` in reverse priority order and releases forced awake state.

## Dependencies

- Includes b43-local headers `b43.h`, `pio.h`, `dma.h`, `main.h`, and `xmit.h`.
- Uses Linux kernel headers for delay, scheduling, and allocation.
- Relies on mac80211 skb metadata and completion APIs: `IEEE80211_SKB_CB()`, `ieee80211_free_txskb()`, and `ieee80211_tx_status_skb()`.
- Uses b43 hardware helpers such as `b43_read16()`, `b43_write16()`, `b43_read32()`, `b43_write32()`, `b43_block_read()`, `b43_block_write()`, `b43_shm_write16()`, `b43_generate_txhdr()`, `b43_txhdr_size()`, `b43_fill_txstatus_report()`, `b43_rx()`, `b43_stop_queue()`, `b43_wake_queue()`, `b43_dma_direct_fifo_rx()`, and `b43_power_saving_ctl_bits()`.

## Integration Points

- Called by the main b43 device bring-up/tear-down path when PIO transfers are selected.
- TX path is invoked by the driver's mac80211 transmit hook after skb queue mapping has been assigned.
- TX status handling integrates with firmware status processing and mac80211 completion reporting.
- RX handling integrates with interrupt or polling paths that identify the PIO RX queue as ready.
- Uses shared b43 scratch buffers `wl->pio_scratchspace` and `wl->pio_tailspace` for temporary TX/RX headers and unaligned tail words.

## Risks

- Queue accounting must stay exactly aligned with hardware FIFO usage. Mismatched `buffer_used` updates can stop queues permanently or overrun hardware buffers.
- Cookie encoding supports queues 0 through 4 and packet slots below `B43_PIO_MAX_NR_TXPACKETS`; malformed or stale cookies can produce warnings and lost completions.
- Revision-dependent register width is central. Using 16-bit operations on rev8+ queues, or 32-bit operations on older queues, would corrupt transfer sequencing.
- Rev8+ TX queue setup uses a fixed `1920` buffer size with a FIXME saying the constant is wrong. That is a known capacity-risk area.
- `b43_pio_handle_txstatus()` assumes `pack->skb` is valid after decoding the cookie; duplicate or invalid status could dereference a null skb.
- RX path has hardware timing assumptions: it waits up to 10 times for `DATARDY` with 10 microsecond delays, then moves on after logging a timeout.

## Test/Build Signals

- Build signals cover prototype consistency with `pio.h`, b43 helper availability, and kernel API compatibility.
- Runtime signals include successful PIO initialization log, successful frame TX/RX under non-DMA transfer mode, queue stop/wake behavior under load, multicast-after-DTIM behavior, TX status completion without accounting warnings, and RX handling for FCS-fail filtering.
- Stress testing should include odd-length TX/RX payloads to exercise tail handling for both 16-bit and 32-bit queue paths.
