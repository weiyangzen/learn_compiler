# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/octeon_iq.h

## Purpose

This header defines the LiquidIO host-to-Octeon instruction queue interface. In driver terminology the queues are Octeon input queues, but from the Linux networking side they are the transmit/control path used to post packet instructions and soft commands to the device.

## Important APIs/Data Structures

- `struct octeon_instr_queue` is the per-IQ runtime object, including ring locks, descriptor base, host and device indices, pending count, doorbell registers, request metadata, and per-queue Tx statistics.
- `struct octeon_request_list` records the host buffer and `REQTYPE_*` for each posted descriptor so completion flushing knows how to free or promote the request.
- `struct octeon_instr_32B`, `struct octeon_instr2_64B`, `struct octeon_instr3_64B`, and `union octeon_instr_64B` describe the 32-byte and 64-byte command formats used by older and CN23xx-style hardware.
- `struct octeon_soft_command` packages a control command, optional data/response DMA buffers, completion state, timeout, callback, and pool linkage.
- Public APIs include IQ setup/teardown, `octeon_send_command()`, `octeon_send_soft_command()`, soft-command pool helpers, request-type free callback registration, IQ flushing, and doorbell ringing.

## Control Flow

- Driver setup allocates an `octeon_instr_queue`, configures descriptor size, binds hardware registers, and starts a doorbell timeout worker through implementations declared here.
- Tx and control paths prepare either NIC packet instructions or soft-command instructions, post them to a ring slot, and store completion metadata in `request_list`.
- Hardware consumes descriptors and advances the read index. `octeon_flush_iq()` and `lio_process_iq_request_list()` reconcile consumed descriptors, free no-response packets, and queue response-bearing soft commands for response processing.
- Soft commands with responses complete through a status word and `struct completion` or a callback, rather than completing at descriptor-fetch time.

## Dependencies

- Uses Linux kernel primitives such as spinlocks, atomics, completions, lists, DMA addresses, and MMIO pointers.
- Depends on LiquidIO common wire structures such as `union oct_txpciq`, `struct octeon_instr_ih2`, `struct octeon_instr_ih3`, `struct octeon_instr_irh`, and `struct octeon_instr_rdp` from other LiquidIO headers.
- Closely coupled to `octeon_device`, `response_manager`, NIC packet preparation, and request-manager implementations.

## Integration Points

- Network Tx uses `octnet_send_nic_data_pkt()` and ultimately `octeon_send_command()` with `REQTYPE_NORESP_NET*` or response request types.
- Control paths use queue 0 because `allow_soft_cmds` and `post_lock` are only enabled there by the implementation.
- BQL and netdev queue restart accounting flow through IQ statistics and completion callbacks declared elsewhere.
- Response manager consumes soft commands moved from IQ completion into ordered response lists.

## Risks

- Ring indices, `instr_pending`, and `request_list` slots must stay synchronized; any mismatch can leak SKBs, double-free buffers, or wedge the queue.
- Queue 0 locking rules differ from data-only queues. Posting soft commands on a non-control queue is invalid.
- Descriptor format selection is chip-dependent; using O2 fields on O3/CN23xx commands, or vice versa, corrupts firmware-visible instructions.
- Timeout, callback, and `caller_is_done` ownership rules around `struct octeon_soft_command` are subtle and can race with response-list cleanup.

## Test/Build Signals

- Build signal: this header must compile with `request_manager.c`, `octeon_nic.c`, `response_manager.c`, and the LiquidIO device files that provide chip-specific register callbacks.
- Runtime signal: increasing `instr_posted`, `instr_processed`, `tx_done`, and `tx_restart` indicate normal queue operation.
- Failure signal: `instr_dropped`, `tx_iq_busy`, DMA mapping failures, or soft-command timeouts indicate pressure, descriptor accounting errors, or firmware/doorbell issues.
