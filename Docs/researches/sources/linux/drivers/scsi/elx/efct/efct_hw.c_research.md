# Research: sources/linux/drivers/scsi/elx/efct/efct_hw.c

## Purpose

`efct_hw.c` is the main hardware abstraction for the EFCT Fibre Channel target driver. It initializes SLI-4 hardware, manages mailbox commands, owns hardware IO object lifetime, formats and submits WQEs, handles EQ/CQ/WQ completions, reads statistics, sends ELS/CT/BLS/FCP operations, and performs reset/teardown.

## Important APIs/Data Structures

- `efct_hw_setup()`: one-time SLI setup, mailbox pools, defaults, queue sizing, SGE limits, and link callback registration.
- `efct_hw_init()`: full hardware bring-up: SLI init, queue init, RQ buffer allocation/posting, FCFI/MRQ registration, request-tag pool, HW IO setup, hash setup, queue arming, and send-frame IO allocation.
- `efct_hw_command()`: mailbox command submission, either polled via bootstrap mailbox or queued asynchronously through MQ.
- `efct_hw_io_alloc()`, `efct_hw_io_free()`, `efct_hw_io_abort()`: exchange object allocation, reference release, wait-free handling, and abort WQE submission.
- `efct_hw_io_init_sges()` and `efct_hw_io_add_sge()`: format SGLs for target read, target write, and target response commands.
- `efct_hw_io_send()`, `efct_hw_bls_send()`, `efct_els_hw_srrs_send()`, `efct_hw_send_frame()`: translate upper-layer requests into SLI WQEs.
- `efct_hw_process()`, `efct_hw_eq_process()`, `efct_hw_cq_process()`, `efct_hw_wq_process()`, `efct_hw_xabt_process()`: interrupt/completion processing.
- `efct_hw_get_link_stats()`, `efct_hw_get_host_stats()`, `efct_hw_firmware_write()`, `efct_hw_port_control()`, `efct_hw_reset()`, `efct_hw_teardown()`: management operations.
- Key state lives in `struct efct_hw`, `struct efct_hw_io`, `struct efct_hw_wqe`, `struct efct_command_ctx`, `struct reqtag_pool`, and the queue objects declared in `efct_hw.h`.

## Control Flow

Setup starts in `efct_hw_setup()`, which zeroes `struct efct_hw`, creates mailbox context pools, initializes locks/lists, calls `sli_setup()`, sets queue sizes and `config.n_io`, and registers `efct_hw_cb_link()` for SLI link events. `efct_hw_init()` then verifies no stale mailbox commands exist, resets IO lists, calls `sli_init()`, creates queues through `efct_hw_init_queues()`, maps WQs to CPUs, allocates/posts RQ buffers, registers FCFI or MRQ configuration, allocates request tags, prepares HW IO objects and SGLs, arms queues, and marks the hardware active.

Runtime command submission branches by operation type. Mailbox commands use `efct_hw_command()`; polled commands serialize on `bmbx_lock`, while asynchronous commands allocate `struct efct_command_ctx`, enqueue it on `cmd_pending`, submit through MQ, and complete through `efct_hw_command_process()`. FCP target IOs arrive from `efct_scsi.c`, build SGLs there, then call `efct_hw_io_send()` to format TRECEIVE/TSEND/TRSP WQEs and write them to a WQ. ELS/CT discovery uses `efct_els_hw_srrs_send()`, and raw small responses use `efct_hw_send_frame()`.

Completion processing starts with `efct_hw_process(vector)`, which locates the EQ and drains EQEs in `efct_hw_eq_process()`. CQEs are decoded in `efct_hw_cq_process()` and dispatched by type: async events to SLI, MQ completions to mailbox processing, WQ completions to request-tag callbacks, WQ-release completions to pending WQE draining, RQ completions to `efct_hw_rqpair_process_rq()`, and XABT completions to `efct_hw_xabt_process()`. WQ IO completions converge at `efct_hw_wq_process_io()`, which converts SLI status/length, may trigger internal abort for exchange-busy originator errors, restores default SGLs, and invokes the saved upper callback.

Teardown and reset are explicit state transitions. `efct_hw_teardown()` disables health checks, flushes completions, cancels mailbox commands, frees DMA allocations, frees SLI queues, tears down queue wrappers, releases request tags and mempools, and returns to `EFCT_HW_STATE_UNINITIALIZED`. `efct_hw_reset()` marks reset in progress, flushes completions when needed, and calls `sli_reset()` or firmware reset plus function reset.

## Dependencies

This file depends heavily on `../libefc_sli/sli4.h` through SLI helpers such as `sli_setup()`, `sli_init()`, `sli_queue_alloc()`, mailbox command builders, WQE builders, CQ/EQ parsers, and resource allocation. It calls into `efct_hw_queues.c` for queue construction and RQ recycling, into `efct_unsol.c` through RQ completion dispatch, into the EFC discovery library through `efc_domain_cb()`, `efc_disc_io_complete()`, and `efc_dispatch_frame()` paths, and into Linux kernel DMA, list, spinlock, mempool, mutex, PCI, and timer infrastructure.

## Integration Points

- `efct_xport.c` calls `efct_hw_setup()`, `efct_hw_init()`, `efct_hw_teardown()`, `efct_hw_port_control()`, and stats APIs during transport lifecycle and FC host attribute handling.
- `efct_scsi.c` calls HW IO allocation, SGL setup helpers indirectly, IO send/abort, BLS send, and async NOP completion to dispatch or recover pending SCSI IOs.
- `efct_unsol.c` receives RQ sequences produced by `efct_hw_rqpair_process_rq()` and frees sequences back through `efct_hw_sequence_free()`.
- Discovery code uses `efct_els_hw_srrs_send()`, `efct_efc_bls_send()`, `efct_issue_mbox_rqst()`, and `efct_efc_hw_sequence_free()` as hardware callbacks.

## Risks

- Completion ordering is delicate: IOs can move among in-use, wait-free, and free lists based on `xbusy`, XABT completions, and krefs.
- Request tags are global 16-bit callback slots; leaks or double frees will break completion routing.
- WQ pending-list abort handling mutates a WQE after initial pending submission, so locking around `queue->lock` is critical.
- Several error paths allocate DMA or HW IOs before later failures; leaks or missing callback cleanup can deadlock pending IO draining.
- `efct_hw_io_lookup()` assumes XRI values map directly from the SLI base resource; invalid or stale XRI values can index incorrectly.
- Link callbacks can trigger domain events asynchronously relative to xport shutdown and reset.
- The code contains duplicated struct members in declarations from the paired header; build coverage is needed to catch drift or compiler issues.

## Test/Build Signals

Build signals should include compiling the EFCT driver with `CONFIG_SCSI_EFCT` and SLI library support enabled, plus warnings for pointer arithmetic, duplicate fields, and missing prototypes. Runtime signals include successful `efct_xport_initialize()`, queue creation logs, FCFI/MRQ registration success, RQ buffer posting, link-up domain discovery, SCSI IO completion callbacks, clean `efct_hw_teardown()`, and absence of request-tag or IO double-free warnings under abort/reset stress.
