# Research: sources/linux/drivers/firmware/tegra/ivc.c

## Purpose
This file implements the Tegra IVC (Inter-VM Communication) shared-memory queue protocol. It provides cache-aware ring-buffer operations, reset synchronization, frame accessors, queue sizing helpers, initialization, and cleanup for communication between the CPU and remote processors such as BPMP.

## Important APIs and Data Structures
`struct tegra_ivc_header` is the shared queue header split into cache-line-aligned TX-owned and RX-owned regions. `enum tegra_ivc_state` models `ESTABLISHED`, `SYNC`, and `ACK` reset states. Exported APIs include `tegra_ivc_read_get_next_frame()`, `tegra_ivc_read_advance()`, `tegra_ivc_write_get_next_frame()`, `tegra_ivc_write_advance()`, `tegra_ivc_reset()`, `tegra_ivc_notified()`, `tegra_ivc_align()`, `tegra_ivc_total_queue_size()`, `tegra_ivc_init()`, and `tegra_ivc_cleanup()`.

## Control Flow
Read and write operations first verify that the local TX state is established and that the queue is not empty or full. When necessary, they invalidate peer-owned cache lines, expose the next frame through an iosys map, advance counters, flush updated cache lines, apply memory barriers, and notify the peer only on empty-to-non-empty or full-to-non-full transitions. Reset writes `SYNC` and notifies the peer. `tegra_ivc_notified()` implements the documented state-transition table, clearing counters and moving through `ACK` to `ESTABLISHED` as both endpoints synchronize.

## Dependencies
The implementation depends on `soc/tegra/ivc.h` for the public `struct tegra_ivc`, iosys-map accessors, DMA mapping/sync APIs when a peer device is supplied, memory barriers, alignment helpers, and WARN/error reporting.

## Integration Points
`bpmp-tegra186.c` uses IVC channels as the transport for BPMP messages. Other Tegra IPC users can initialize queues over normal or I/O memory and supply a notify callback that rings the relevant hardware doorbell.

## Risks
Correctness depends on strict cache-line ownership, 64-byte alignment, memory barriers, and peer notification semantics. `tegra_ivc_empty()` treats over-full counters as empty to avoid denial-of-service behavior from a malicious peer, so consumers must not assume every invalid state is reported as an error. Queue regions are rejected if they overlap or if `num_frames * frame_size` overflows 32-bit range. `iosys_map_get_vaddr()` warns for I/O memory when peer DMA mapping is requested, so the initialization mode must match memory type.

## Test and Build Signals
Build signals require Tegra IVC config and public SoC headers. Runtime tests should cover aligned initialization, reset handshake convergence, read/write frame round trips, full/empty notification transitions, DMA-backed and physical-address-backed operation, cleanup unmapping, and rejection of unaligned, overlapping, or oversized queue parameters.
