# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/octeon_droq.c

## Purpose
`octeon_droq.c` implements Descriptor Ring Output Queue handling for LiquidIO. From the host perspective, DROQs are receive queues: this file allocates receive descriptor rings and buffers, checks hardware packet counts, converts completed descriptors into SKBs or slow-path receive records, refills credits, dispatches firmware opcodes, supports NAPI polling, handles low-buffer recovery, and registers per-DROQ receive operations.

## Important APIs/Data Structures
- `struct __dispatch` stores deferred slow-path dispatch work with receive info and function pointer.
- `octeon_droq_check_hw_for_pkts()` reads the packets-sent register and updates `pkts_pending`.
- `octeon_init_droq()` allocates descriptor DMA memory, receive-buffer list, ring buffers, configures thresholds, initializes dispatch list, and calls chip-specific OQ register setup.
- `octeon_delete_droq()` tears down buffers, DMA ring, queue mask, and queue structure.
- `octeon_create_recv_info()` builds `struct octeon_recv_info`/`octeon_recv_pkt` for slow-path packets and detaches buffers from the ring.
- `octeon_droq_refill()` and `octeon_retry_droq_refill()` replenish receive buffers and return credits to hardware.
- `octeon_droq_fast_process_packets()` is the main packet processing loop for both fast network data and slow dispatch packets.
- `octeon_droq_process_packets()` and `octeon_droq_process_poll_pkts()` are interrupt/tasklet and polling entry points.
- `octeon_register_droq_ops()` and `octeon_unregister_droq_ops()` attach raw fast-path handlers such as NIC receive callbacks.

## Control Flow
Initialization starts from a preallocated `oct->droq[q_no]`, clears it, chooses interrupt/refill settings from chip config, allocates the DMA descriptor ring and receive-buffer list, fills descriptors with mapped buffers, computes the maximum safe empty descriptor threshold, initializes a dispatch list, and programs OQ registers through `oct->fn_list.setup_oq_regs()`.

On interrupt or poll, the driver reads hardware packet counts into `pkts_pending`, caps work by budget, and iterates descriptors. Each packet's `octeon_droq_info` is byte-swapped and length-adjusted. If `opcode_slow_path()` is true, the code creates a receive-info record and queues it on `droq->dispatch_list`; otherwise it builds/reuses a NIC buffer and calls `droq->ops.fptr()` with NAPI context. Processed descriptors increase `refill_count`; once the threshold is reached, buffers are refilled and credits are written back after a memory barrier.

After ring processing, queued slow-path dispatch entries are removed and invoked with the registered opcode argument. If packets remain pending, the interrupt-mode entry returns nonzero so the caller can reschedule. Poll mode loops until budget is consumed or no packets remain.

## Dependencies
- Linux PCI, netdevice, vmalloc, DMA mapping, page/SKB helpers, atomics, and list APIs.
- Shared ABI from `liquidio_common.h`, especially receive headers, frame length constants, and `opcode_slow_path()`.
- Device, IQ, response manager, network, and chip register headers for queue state, dispatch lookup, register programming, and OOM scheduling.

## Integration Points
- `octeon_device.c` calls `octeon_init_droq()` and `octeon_delete_droq()` during device setup/teardown.
- NIC setup registers DROQ ops for normal network RX, while slow-path handlers are registered through the device dispatch table.
- VF representor RX uses dispatch registration and receives `struct octeon_recv_info` objects created here.
- Interrupt handlers call `octeon_enable_irq()` and packet processing entry points to acknowledge queue progress.

## Risks
- Receive buffer ownership is subtle: buffers may be recycled, detached for dispatch, freed on no handler, or moved during refill pullup.
- Low-memory behavior depends on `refill_count`, credit register values, and OOM work scheduling; regressions can starve RX.
- Length and buffer-count calculations assume firmware-provided lengths are valid after byte swap; malformed descriptors can advance ring indices incorrectly.
- Slow-path dispatch is deferred until after ring processing; handlers must not assume descriptor buffers remain owned by the ring.
- `octeon_init_droq()` calls `octeon_delete_droq()` on failure, so partial initialization fields must be valid enough for teardown.

## Test/Build Signals
- Build with LiquidIO RX paths enabled.
- Runtime signals include successful DROQ init logs, packet receive counters, refill credit writes, and absence of `No dispatch function` errors for expected opcodes.
- Test normal RX, multi-buffer jumbo RX, slow-path NIC info/representor packets, NAPI poll budget limits, forced allocation failures, OOM refill retry, and queue deletion.
