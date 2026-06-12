# Research: sources/linux/drivers/net/wireless/broadcom/b43/pio.h

## Purpose

`pio.h` declares the register layout, queue state structures, inline MMIO accessors, and public entry points for b43 Programmed I/O transfers. It is the interface used by `pio.c` and by the rest of the driver when PIO mode is selected.

The header captures two hardware generations: 16-bit PIO queues for core revisions up to 7 and 32-bit PIO queues for revision 8 and later.

## Important APIs/Data Structures

- Register macros:
  - `B43_PIO_TXCTL`, `B43_PIO_TXDATA`, and `B43_PIO_TXQBUFSIZE` describe older TX queue registers.
  - `B43_PIO_RXCTL` and `B43_PIO_RXDATA` describe older RX queue registers.
  - `B43_PIO8_TXCTL`, `B43_PIO8_TXDATA`, `B43_PIO8_RXCTL`, and `B43_PIO8_RXDATA` describe revision 8+ 32-bit queue registers.
  - Control bits cover byte-lane write enables, EOF, frame ready, data ready, queue suspend, queue flush, and FIFO-ready state.
- `B43_PIO_MAX_NR_TXPACKETS` limits the number of in-flight TX packet metadata slots to 32 per queue.
- `struct b43_pio_txpacket` links an skb to its owning TX queue and packet-slot index.
- `struct b43_pio_txqueue` stores device pointer, MMIO base, buffer capacity/accounting, free packet slots, stopped state, queue index, mac80211 priority, packet metadata array, free-list, and core revision shortcut.
- `struct b43_pio_rxqueue` stores device pointer, MMIO base, and core revision shortcut.
- Inline accessors `b43_piotx_read16()`, `b43_piotx_read32()`, `b43_piotx_write16()`, `b43_piotx_write32()`, `b43_piorx_read16()`, `b43_piorx_read32()`, `b43_piorx_write16()`, and `b43_piorx_write32()` add queue MMIO base offsets around common b43 register helpers.
- Public APIs declared for initialization/free, TX, TX status, RX, and TX suspend/resume.

## Control Flow

The header does not implement high-level flow, but it defines the contracts that `pio.c` follows:

1. A caller initializes queues through `b43_pio_init()`.
2. TX callers submit skbs with `b43_pio_tx()`.
3. Firmware status code calls `b43_pio_handle_txstatus()` with a b43 TX status record.
4. RX-ready processing drains frames through `b43_pio_rx()`.
5. Power management or channel-state transitions pause and resume TX with `b43_pio_tx_suspend()` and `b43_pio_tx_resume()`.

## Dependencies

- Includes `b43.h` for `struct b43_wldev`, TX status declarations, and MMIO helpers.
- Includes Linux kernel headers for interrupts, I/O helpers, linked lists, and skbuff handling.
- Depends on the common b43 register access functions wrapped by the inline helpers.

## Integration Points

- `pio.c` owns the implementation of all declared functions and the lifecycle of the queue structures.
- The larger b43 core stores PIO queue pointers in the device PIO state and calls these APIs when not using DMA transfers.
- mac80211 integration flows through skb queue mappings and TX status callbacks, while this header preserves only the PIO-facing state.
- Register constants must align with hardware MMIO base constants defined elsewhere in the b43 driver.

## Risks

- The same logical control operations have different bit widths and bit positions across pre-rev8 and rev8+ definitions; callers must select accessors by queue revision.
- `buffer_size`, `buffer_used`, and `free_packet_slots` are small integer fields. Accounting mistakes or unusually large frames can cause overflows or incorrect queue stops if validation changes.
- `packets_list` and `packets[]` are tightly coupled. Packet slots must be returned exactly once on TX status or cleanup.
- The inline accessors trust `mmio_base`; incorrect setup will redirect all queue register I/O.

## Test/Build Signals

- Included by `pio.c`; prototype or structure mismatches surface when building `pio.o`.
- Runtime validation depends on PIO-mode device operation: queue initialization, TX completion, RX delivery, odd-byte tail handling, and suspend/resume register bit behavior.
- Static checks should watch for accidental changes to queue constants and structure fields used by cookie encoding in `pio.c`.
