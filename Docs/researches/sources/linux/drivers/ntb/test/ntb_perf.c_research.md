# Research: sources/linux/drivers/ntb/test/ntb_perf.c

## Purpose
This file implements a raw NTB performance measurement client. It negotiates inbound and outbound memory-window buffers with each peer, then uses debugfs to run copy workloads into peer memory windows and report throughput per worker thread.

## Important APIs/data structures
`struct perf_ctx` is the device-wide state: NTB pointer, global port index, peer array, test thread array, command send/receive function pointers, busy flag, test peer, and debugfs directory. `struct perf_peer` tracks per-peer inbound/outbound buffers, translated addresses, service work, status bits, and initialization completion. `struct perf_thread` tracks a worker's source buffer, copied byte count, duration, DMA channel, synchronization state, and work item.

The command protocol uses `enum perf_cmd` for size exchange, translation exchange, clear, done, and link-up state. It can be carried either in NTB message registers or in scratchpads plus doorbells.

## Control flow
Probe allocates context, computes global indexes, maps outbound peer memory windows, initializes worker state, chooses a command service, registers NTB callbacks, unmasks the chosen command notification path, enables the link, and creates debugfs files.

On link-up, each peer service starts by sending outbound buffer size. The peer replies by allocating an inbound coherent buffer, programming `ntb_mw_set_trans()`, sending its translation address, then programming the outbound peer translation with `ntb_peer_mw_set_trans()`. Completion marks the peer ready. Writing a peer index to debugfs `run` waits for that peer's initialization, marks the test busy, queues `tcnt` workers, and waits for all workers to finish. Workers fill source buffers with random data and copy chunks to the mapped outbound window using CPU `memcpy_toio()` or DMAEngine.

## Dependencies
The file depends on NTB peer and inbound memory-window APIs, link/doorbell/message/scratchpad callbacks, debugfs, DMA coherent allocation, DMAEngine, workqueues, wait queues, completions, random data generation, and PCI/NUMA helpers.

## Integration points
It registers as an `ntb_client`. Debugfs files under `ntb_perf/<device>` include `info`, `run`, `threads_count`, and read-only views of `chunk_order`, `total_order`, and `use_dma`. It is a consumer of NTB hardware driver memory-window correctness and can stress DMA paths.

## Risks
The command protocol assumes reliable message or scratchpad/doorbell exchange and uses retry loops with sleeps. Multi-peer global index arithmetic is central to scratchpad addressing. Test execution coordinates worker cancellation, DMA completion, and peer buffer teardown through atomic counters and work cancellation. `max_mw_size`, `chunk_order`, and `total_order` can shape memory pressure and runtime duration. DMA mapping of MMIO peer windows must match hardware capabilities.

## Test/build signals
The module builds under `CONFIG_NTB_PERF`. Runtime signals include successful creation of `/sys/kernel/debug/ntb_perf/<device>/info`, peer link status changing to up, peer buffer addresses and translations appearing in `info`, `echo <peer> > run` completing, and `cat run` reporting copied bytes, duration, and MB/s per thread.
