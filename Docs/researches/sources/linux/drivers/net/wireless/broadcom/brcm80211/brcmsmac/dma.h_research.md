# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/dma.h

## Purpose

`dma.h` declares the public brcmsmac DMA interface used by the common MAC layer and related driver code. It exposes minimal register layouts, the public DMA counter/control structure, TX reclaim range semantics, lifecycle functions, TX/RX operations, packet walking support, and a BCM47XX-specific workaround for delayed DMA length updates.

## Important APIs and Data Structures

- `DMA_TX` and `DMA_RX` identify descriptor-ring direction for internal allocation/setup calls.
- `struct dma32diag` describes diagnostic FIFO access registers for 32-bit addressing contexts.
- `struct dma64regs` describes the per-channel 64-bit DMA register block: `control`, `ptr`, descriptor table base address low/high words, and status registers.
- `enum txd_range` selects TX reclaim scope: all descriptors, transmitted descriptors, or DMA-transferred descriptors.
- `struct dma_pub` is the read-mostly public view of DMA state, including `txavail`, `dmactrlflags`, RX error counters (`rxgiants`, `rxnobuf`), and TX descriptor exhaustion counter (`txnobuf`).
- Public functions cover attach/detach, RX init/fill/reset/reclaim/receive, TX init/fast path/reset/suspend/resume/reclaim/pending/kick, variable lookup, counter reset, next-TX-packet retrieval, and queued-packet walking.
- `dma_spin_for_len()` is a static inline platform workaround that waits for DMA to publish a nonzero packet length on `CONFIG_BCM47XX`.

## Control Flow

Consumers call `dma_attach()` with a device name, common driver context, TX/RX register bases, descriptor counts, RX sizing, post count, and RX offset. The returned `struct dma_pub *` is passed back to all subsequent functions. Normal startup initializes RX and TX rings with `dma_rxinit()` and `dma_txinit()`, posts RX buffers with `dma_rxfill()`, sends packets with `dma_txfast()`, receives frames through `dma_rx()`, and periodically reclaims TX/RX buffers. Shutdown or error paths call reset/reclaim helpers and finally `dma_detach()`.

The header itself does not implement these flows except for `dma_spin_for_len()`. That inline helper is invoked after an RX length read; on BCM47XX it busy-waits on an uncached view of the skb data until DMA has updated the length and then writes the little-endian value back into the normal buffer.

## Dependencies

The header includes Linux delay and skb definitions plus local `types.h` for forward declarations such as `struct brcms_c_info`. It expects Linux integer types and kernel allocation/networking types to be available through included headers. The inline workaround uses `KSEG1ADDR`, `udelay()`, `cpu_to_le16()`, and `struct sk_buff`.

## Integration Points

`dma.c` is the primary implementation of every declared function. Common brcmsmac code uses `struct dma_pub` for flow-control counters without needing private ring internals. The TX reclaim enum aligns mac80211/common-layer cleanup decisions with hardware descriptor state. `dma_walk_packets()` is an integration hook for code that must mutate queued packet metadata after packets have already entered the DMA queue.

## Risks

- The public structure exposes mutable counters and `dmactrlflags`; callers that alter them indirectly through returned addresses or assumptions can affect DMA behavior.
- The `dma_getvar()` string API is weakly typed and currently meaningful only for known names such as `&txavail`.
- `dma_spin_for_len()` is a busy-wait workaround and can delay CPU progress if hardware never updates the length, though it is compiled only for BCM47XX.
- `struct dma64regs` and bit-level semantics must remain synchronized with hardware definitions used in `dma.c`.

## Test and Build Signals

Build signals include successful inclusion from both DMA implementation and common driver code, correct availability of Linux skb/delay APIs, and no missing forward declarations from `types.h`. Runtime signals come from callers successfully attaching DMA, observing `txavail`, resetting counters, transmitting, receiving, reclaiming, and on BCM47XX avoiding zero-length RX frames after the length-spin workaround.
