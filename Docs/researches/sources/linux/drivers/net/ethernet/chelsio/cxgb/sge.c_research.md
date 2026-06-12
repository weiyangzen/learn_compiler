# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb/sge.c

## Purpose

`sge.c` implements the Scatter Gather Engine data path for the cxgb driver. It owns DMA command queues, receive free lists, the response queue, NAPI receive processing, transmit descriptor generation, TX completion reclaim, interrupt handling, VLAN/checksum/TSO CPL headers, coalescing, per-port SGE statistics, T204 TX scheduling, and T2 ESPI stuck-packet workarounds.

## Important APIs/Data Structures

- Hardware descriptors: `struct cmdQ_e`, `struct freelQ_e`, and `struct respQ_e` describe command, free-list, and response queue entries with endian-specific layouts.
- Software descriptors: `struct cmdQ_ce` and `struct freelQ_ce` track SKBs and DMA mapping metadata for each hardware entry.
- Queue state: `struct cmdQ`, `struct freelQ`, and `struct respQ` track indices, generation bits, credits, sizes, DMA addresses, and locks.
- Scheduler state: `struct sched_port` and `struct sched` implement T204 per-port transmit pacing.
- `struct sge` is the main object containing adapter backpointer, queues, timers, stats, per-CPU port stats, VLAN/control shadow state, optional scheduler, and ESPI workaround SKBs.
- Public entry points include `t1_sge_create()`, `t1_sge_configure()`, `t1_sge_destroy()`, `t1_sge_start()`, `t1_sge_stop()`, `t1_start_xmit()`, `t1_poll()`, `t1_interrupt()`, `t1_interrupt_thread()`, interrupt control helpers, coalescing helpers, VLAN mode, and statistics getters.
- Module parameter `copybreak` controls when small RX packets are copied instead of consuming an entire receive buffer.

## Control Flow

Creation allocates `struct sge`, per-port per-CPU stats, timers, optional T2/T204 scheduler/workaround state, and default queue/coalescing sizes. Configuration allocates coherent RX/TX rings and software context arrays, programs SGE registers, and reports jumbo buffer payload capacity. Starting SGE refills both free lists, writes `A_SG_CONTROL`, rings free-list doorbells, starts TX reclaim, and starts the ESPI workaround timer on T2. Stopping disables SGE, deletes timers, stops the scheduler, and frees retained workaround SKBs.

Transmit enters at `t1_start_xmit()`. Non-CPL packets get a CPL TX or LSO header, VLAN/checksum/TSO metadata, optional headroom reallocation, size validation, and a saved ARP SKB for the ESPI workaround. `t1_sge_tx()` locks the command queue, reclaims completed descriptors, checks credits, stops the netdev queue near exhaustion, optionally passes T204 traffic through the scheduler, reserves descriptor slots, writes DMA descriptors, and rings the correct doorbell. TX completion is driven by response-queue credit returns and the reclaim timer.

Receive and interrupt processing are response-queue driven. The hard IRQ first handles pending responses; pure responses can be consumed in hard IRQ, while data responses schedule NAPI. `process_responses()` batches command-queue credit updates, handles free-list exhaustion flags, receives Ethernet packets through `sge_rx()`, refills free lists, and returns response credits. `sge_rx()` obtains or copies the packet buffer, strips the CPL RX header, assigns the target netdev, validates checksum/VLAN metadata, updates per-port stats, and calls `netif_receive_skb()`. Slow or fatal interrupts are delegated to common adapter handling and the threaded interrupt path.

## Dependencies

The file includes `common.h`, Linux PCI/time/netdevice/skbuff/VLAN/TCP/IP/slab/prefetch headers, and listed cxgb headers `cpl5_cmd.h`, `sge.h`, `regs.h`, and `espi.h`. It depends on adapter state from common code, register definitions from `regs.h`, CPL wire formats from `cpl5_cmd.h`, ESPI monitor helpers from `espi.c`, Linux DMA mapping APIs, NAPI, timers, tasklets, per-CPU allocation, and netdev queue APIs.

## Integration Points

- `cxgb2.c` uses SGE for transmit, NAPI polling, IRQ handlers, start/stop, coalescing, ring configuration, VLAN feature changes, and ethtool stats.
- `regs.h` supplies every SGE register, doorbell, interrupt, and control bit used here.
- `espi.c` monitor helpers are used by `espibug_workaround()` and `espibug_workaround_t204()`.
- CPL headers from `cpl5_cmd.h` define the RX/TX metadata exchanged with hardware.
- Link changes call `t1_sched_update_parms()` to adjust T204 scheduler speed.
- Netdev features from `cxgb2.c` control checksum, TSO, RX checksum, VLAN insertion/extraction, and packet sizing behavior.

## Risks

The file is concurrency-sensitive: command queues are protected by spinlocks, response processing runs in hard IRQ/NAPI, timers reclaim TX buffers, tasklets schedule T204 traffic, and interrupt masking interacts with threaded recovery. DMA descriptor generation depends on correct generation-bit transitions and memory barriers before valid flags/doorbells. RX assumes each data response consumes one free-list buffer and asserts SOP/EOP. `process_pure_responses()` uses `napi_enable()` to undo schedule preparation, which is unusual and fragile. The ESPI workaround retains SKB references and rewrites packet data for stuck-packet flushing.

## Test/Build Signals

Build signals include successful descriptor layouts for the target endian configuration, exported SGE symbols matching `sge.h`, and references from `cxgb2.c` resolving. Runtime signals include stable open/close cycles, packet TX/RX under load, no DMA mapping leaks, correct TX queue stop/wake behavior, NAPI budget handling, ethtool SGE stats movement, VLAN/checksum/TSO correctness, interrupt error counters staying quiet, coalescing updates changing interrupt pacing, and T2/T204 workaround timers not causing leaks or queue stalls.
