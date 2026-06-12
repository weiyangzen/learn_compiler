# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/request_manager.c

## Purpose

This file implements LiquidIO instruction queue allocation, descriptor posting, doorbell management, IQ completion flushing, request metadata cleanup, and soft-command buffer pool management.

## Important APIs/Data Structures

- `octeon_init_instr_queue()`, `octeon_setup_iq()`, and `octeon_delete_instr_queue()` manage IQ ring memory, request lists, locks, hardware register setup, and doorbell timeout workqueues.
- `octeon_send_command()` posts a prepared descriptor to an IQ and optionally rings the doorbell.
- `lio_process_iq_request_list()` handles descriptors fetched by Octeon and dispatches cleanup by request type.
- `octeon_prepare_soft_command()` and `octeon_send_soft_command()` build and post control soft commands.
- Soft-command pool APIs allocate, free, and clean done/zombie soft-command lists.

## Control Flow

- IQ setup selects chip configuration, allocates coherent descriptor memory and a `request_list`, initializes indices and locks, sets 32/64-byte mode, calls chip-specific register setup, and starts `check_db_timeout`.
- Posting checks ring capacity, copies the descriptor into the ring, advances `host_write_index`, increments `fill_cnt` and `instr_pending`, records request metadata, updates stats/BQL, and rings the doorbell when thresholds require it.
- Hardware fetch completion is detected by chip-specific read-index updates in `octeon_flush_iq()`. Completed descriptors are processed from `flush_index` to `octeon_read_index`.
- No-response network requests call registered free functions. Response-bearing requests are moved to `OCTEON_ORDERED_SC_LIST` for response polling.
- Soft-command allocation carves context, data, and response regions from fixed 2048-byte coherent pool buffers with 128-byte alignment for data and response areas.

## Dependencies

- Uses Linux PCI, netdevice, vmalloc, DMA-coherent allocation, spinlocks, atomics, delayed work, and memory barriers.
- Depends on LiquidIO chip configuration and function callbacks from CN66xx/CN23xx PF/VF device code.
- Integrates with `response_manager`, `octeon_network` BQL helpers, and NIC command builders.

## Integration Points

- `octnet_send_nic_data_pkt()` and `octnet_send_nic_ctrl_pkt()` ultimately submit through this file.
- Netdev Tx completion accounting is reported through `octeon_update_tx_completion_counters()` and `octeon_report_tx_completion_to_bql()`.
- `response_manager.c` polls ordered soft commands that this file queues after IQ fetch completion.
- Device remove paths call wait/free helpers to drain pending descriptors and soft commands.

## Risks

- IQ ring state spans `host_write_index`, `octeon_read_index`, `flush_index`, `instr_pending`, `fill_cnt`, and `request_list`; inconsistent updates can leak buffers or stall Tx.
- `reqtype_free_fn` is indexed by device id and request type; missing registration can call a null function for completed network packets.
- Doorbell timeout work runs periodically and must be canceled before queue memory is freed.
- Soft-command pool entries are fixed-size; oversized data/response/context requests only trigger `WARN_ON`, so callers must keep sizes within bounds.
- The CN23xx and CN6xxx soft-command preparation paths share API semantics but write different descriptor layouts.

## Test/Build Signals

- Build signal: exported IQ and soft-command APIs must link with NIC, response, and device-specific setup files.
- Runtime signal: `instr_posted` tracks submissions, `instr_processed` tracks hardware fetches, and BQL completions keep netdev queues flowing.
- Failure signal: `IQ_SEND_FAILED`, growing `instr_pending`, doorbell timeout activity, soft-command pool exhaustion, or zombie soft commands indicate queue or firmware-response problems.
