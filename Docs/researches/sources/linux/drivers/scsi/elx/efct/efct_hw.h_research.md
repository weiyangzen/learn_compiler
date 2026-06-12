# Research: sources/linux/drivers/scsi/elx/efct/efct_hw.h

## Purpose

`efct_hw.h` defines the EFCT hardware-layer contract. It publishes PCI IDs, queue limits, hardware state enums, IO types, mailbox and WQE callback state, queue wrapper structures, hardware configuration/state, and prototypes used by xport, SCSI, unsolicited-frame, and discovery code.

## Important APIs/Data Structures

- Constants: EFCT PCI vendor/device IDs, queue counts/depths, RQ buffer sizes, MRQ limits, WQEC cadence, send-frame timeout, and FDT transfer hint.
- Enums: `efct_cmd_opts`, `efct_hw_reset`, `efct_hw_topo`, `efct_hw_io_type`, `efct_hw_io_state`, `efct_hw_port`, link/host statistic identifiers, `efct_hw_state`, and `efct_hw_wq_steering`.
- `struct efct_command_ctx`: persistent async mailbox command context.
- `struct efct_hw_io`: per-exchange HW state: kref, WQE, XRI indicator, request tags, SGLs, WQ assignment, callbacks, abort state, and completion latches.
- `struct efct_hw`: top-level hardware object with SLI state, queue storage, hashes, IO pools, command queues, DMA buffers, stats, and request-tag pool.
- Queue wrappers: `struct hw_eq`, `hw_cq`, `hw_mq`, `hw_wq`, and `hw_rq` bind driver metadata to SLI queues.
- Request tag support: `struct hw_wq_callback` and `struct reqtag_pool`.
- Function prototypes cover setup/init, queue creation/teardown, RX posting, mailbox commands, HW IO send/abort/free, completion processing, stats, firmware write, async calls, send-frame, BLS/ELS, port control, and reset.

## Control Flow

The header encodes the layering used by the implementation. Upper layers first call `efct_hw_setup()` and `efct_hw_init()`, then use `efct_hw_io_alloc()` plus SGL helpers and `efct_hw_io_send()` for target IOs. Interrupt handlers enter through `efct_hw_process()`, which fans out to EQ/CQ/WQ/RQ/XABT handlers declared here. Shutdown paths use `efct_hw_io_abort_all()`, `efct_hw_teardown()`, and `efct_hw_reset()`. Queue creation follows the `efct_hw_new_*()` and `efct_hw_del_*()` wrappers, while RQ completion uses `efct_hw_rqpair_process_rq()` and `efct_hw_sequence_free()`.

## Dependencies

The header includes `../libefc_sli/sli4.h`, so its types are tied to SLI-4 queue, WQE, mailbox, SGE, BLS, ELS, CT, and link structures. It also assumes Linux kernel types such as `struct list_head`, `struct kref`, `spinlock_t`, `mempool_t`, `atomic_t`, `struct pci_dev`, and DMA descriptors from surrounding EFCT headers.

## Integration Points

- `efct_hw.c` implements most prototypes and uses every major structure.
- `efct_hw_queues.c` implements queue wrappers and RQ-pair sequence recycling.
- `efct_scsi.c` uses HW IO, SGL, send, abort, async-call, and BLS APIs.
- `efct_xport.c` uses setup/init/teardown, stats, link speed, port control, and reset-facing APIs.
- `efct_unsol.c` uses sequence-free and send-frame paths through the implementation.

## Risks

- This header is a shared ABI inside the driver; field layout changes in `struct efct_hw_io` or `struct efct_hw` affect multiple asynchronous paths.
- Queue and IO maximums are fixed-size arrays; configuration must stay within those limits.
- `struct efct_hw_io` and `struct hw_wq` show duplicate member declarations in the source snapshot, which is a direct compile risk unless the checked tree has compensating edits elsewhere.
- Inline sequence copy/free helpers currently assume only RQ-pair mode.
- Request tags use `U16_MAX` entries, so memory footprint and allocation failure handling matter during init.

## Test/Build Signals

Build should validate that all prototypes match implementation signatures and that duplicate struct fields are rejected or resolved. Useful static signals include no sparse warnings for endian/DMA fields and no missing declarations for SLI helpers. Runtime validation comes indirectly through successful hardware initialization, WQ/RQ completion routing, SCSI target IO, aborts, link stats, and clean teardown.
