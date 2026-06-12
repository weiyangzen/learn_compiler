# Research: sources/linux/drivers/net/ethernet/samsung/sxgbe/sxgbe_dma.c

## Purpose
`sxgbe_dma.c` implements DMA engine operation callbacks for Samsung SXGBE. It configures AXI/system bus behavior, initializes DMA channels and descriptor rings, starts/stops TX/RX channels, enables/disables interrupts, decodes DMA interrupt status, programs RX watchdog coalescing, and enables TSO per channel.

## Important APIs/Data Structures
- `sxgbe_get_dma_ops()` returns the static `sxgbe_dma_ops` table.
- `sxgbe_dma_init()` programs system bus burst behavior.
- `sxgbe_dma_channel_init()` programs per-channel control, TX/RX descriptor base addresses, tail pointers, ring lengths, and interrupt enable.
- `sxgbe_tx_dma_int_status()` and `sxgbe_rx_dma_int_status()` return `enum dma_irq_status` bits and increment `struct sxgbe_extra_stats` counters.
- Register access is through `readl()`/`writel()` using `sxgbe_reg.h` macros.

## Control Flow
Global DMA init reads the system bus mode register, optionally enables undefined bursts, ORs in the burst length map, and writes it back. Channel init optionally enables fixed-burst PBL x8 mode, programs TX/RX PBL values, writes high/low descriptor base addresses, computes descriptor tail pointers from ring size and `SXGBE_DESC_SIZE_BYTES`, writes ring lengths, and enables interrupts.

Start/stop helpers iterate over TX or RX channel counts and set/clear enable bits; queue-specific TX helpers operate on one channel. Interrupt status helpers read a channel status register, distinguish normal vs abnormal summary paths, map individual interrupt bits to return flags, update extended stats, compute a clear mask, and write served bits back. RX watchdog writes the RIWT value for all RX queues. TSO enable sets the channel TX TSE bit.

## Dependencies
The file depends on Linux delay/export/MMIO/netdevice/PHY headers and local `sxgbe_common.h`, `sxgbe_dma.h`, `sxgbe_reg.h`, and `sxgbe_desc.h`. Descriptor size constants come from `sxgbe_desc.h`; return bits and statistics come from `sxgbe_common.h`.

## Integration Points
The main SXGBE driver calls `dma_ops` during probe/open, interrupt handling, NAPI scheduling, coalescing changes, and TSO setup. `sxgbe_ethtool.c` indirectly calls `rx_watchdog()` when changing RX coalescing.

## Risks
In `sxgbe_dma_channel_init()`, the RX tail pointer calculation writes to `SXGBE_DMA_CHA_RXDESC_LADD_REG()` rather than a distinct RX tail-pointer register, which may overwrite the RX descriptor base low address if the macro names reflect hardware intent. Interrupt handlers use `if normal ... else if abnormal`, so simultaneous normal and abnormal summary bits process only the normal branch. Some fatal bus error subfields increment "write/buffer" errors by implication when read/descriptor bits are absent. Channel count arguments are trusted and not bounded here.

## Test/Build Signals
Build signals are successful linkage through `sxgbe_get_dma_ops()`. Runtime validation includes successful DMA ring start, packet TX/RX, interrupt return flags matching NAPI scheduling, ethtool coalescing applying RIWT to hardware, TSO operation, and error counters increasing under injected DMA faults.
