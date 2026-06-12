# Research: sources/linux/drivers/net/ethernet/sunplus/spl2sw_int.c

## Purpose
This file implements the Sunplus interrupt handler and RX/TX NAPI poll routines. It bridges hardware descriptor completion into Linux SKB receive and TX completion accounting.

## Important APIs/Data Structures
Exported functions are `spl2sw_rx_poll()`, `spl2sw_tx_poll()`, and `spl2sw_ethernet_interrupt()`. They use `struct spl2sw_common`, descriptor rings, SKB info arrays, netdev stats, and the interrupt mask/status registers.

## Control Flow
The IRQ handler reads and clears interrupt status, masks RX or TX completion interrupts, records descriptor error stats, and schedules the relevant NAPI instance. RX poll walks high-priority then low-priority RX rings, stops at hardware-owned descriptors, validates source port and length, unmaps DMA, builds an SKB, passes it to `netif_receive_skb()`, allocates/remaps a replacement buffer, and returns ownership to hardware. TX poll walks completed TX descriptors, derives target netdev from VLAN bits, updates stats, unmaps/frees SKBs, advances `tx_done_pos`, clears full state, wakes stopped queues, unmasks TX interrupts, and completes NAPI.

## Dependencies
It depends on NAPI, SKB allocation/receive, DMA mapping, register MMIO, spinlocks, bitfield helpers, and Sunplus descriptor/interrupt definitions.

## Integration Points
`spl2sw_driver.c` registers the IRQ and NAPI callbacks. `spl2sw_desc.c` prepares descriptors consumed here. `spl2sw_mac.c` configures interrupt masks and descriptor base addresses.

## Risks
`h_desc` is used when processing queue 1 after being assigned at the end of queue 0 processing; changes to queue iteration order could break that assumption. RX allocation failure leaves a descriptor without a replacement buffer until reset/refill. NAPI unconditionally calls `napi_complete()` instead of budget-aware completion, which may interact poorly with heavy traffic.

## Test/Build Signals
Runtime validation should include RX/TX interrupt delivery, NAPI polling under load, descriptor error interrupts, RX memory pressure, queue full/wake behavior, and packet routing stats per port.
