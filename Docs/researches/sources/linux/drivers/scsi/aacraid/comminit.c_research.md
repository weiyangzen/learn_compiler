# Research: sources/linux/drivers/scsi/aacraid/comminit.c

## Purpose
`comminit.c` initializes and shuts down the AAC firmware communication interface. It allocates the shared DMA communication region, builds adapter init blocks and host response queues, initializes legacy producer/consumer queues, selects interrupt vector mode, negotiates communication capabilities, sets up FIB storage, and sends adapter shutdown requests.

## Important APIs/Data Structures
The file exports `struct aac_common aac_config`, `aac_send_shutdown()`, `aac_define_int_mode()`, and `aac_init_adapter()`. Important local helpers are `aac_is_msix_mode()`, `aac_change_to_intx()`, `aac_alloc_comm()`, `aac_queue_init()`, `wait_for_io_iter()`, `aac_wait_for_io_completion()`, and `aac_comm_init()`.

Important shared structures are `struct aac_dev`, `struct aac_queue_block`, `struct aac_queue`, `struct aac_entry`, `union aac_init`, `struct hw_fib`, and interrupt/communication constants from `aacraid.h`. `aac_alloc_comm()` lays out one coherent DMA allocation containing adapter FIB space, optional host RRQ space, the init block, aligned queue headers/entries, and the firmware printf buffer.

## Control Flow
`aac_init_adapter()` starts by initializing locks and conservative defaults: 512-byte FIBs, producer communication, 32-bit SG sizing, no raw IO, and no shutdown. If firmware is still in MSI-X mode, SRC adapters are switched back to INTx before negotiation. The function sends `GET_ADAPTER_PROPERTIES` to discover new-communication support, raw 64-bit support, doorbell mask, SA firmware, soft reset support, and whether a larger MMIO mapping is needed. It then sends `GET_COMM_PREFERRED_SETTINGS` to negotiate max sectors, FIB size, SG limits, outstanding command limit, and max AIF count.

If the adapter is SRC, `aac_define_int_mode()` chooses MSI-X vector count from firmware preferences, online CPU count, hardware support, sync mode, and adapter limits. It computes `dev->vector_cap`, which later determines response queue partitioning. `aac_init_adapter()` then allocates `dev->queues`, calls `aac_comm_init()` to allocate and initialize shared communication queues, runs `aac_fib_setup()` to allocate driver FIB contexts, and initializes the management FIB context lists.

`aac_alloc_comm()` performs the shared DMA memory layout. For type1/type2/type3 communication it reserves host RRQ memory; for type3 SA firmware it reserves per-vector RRQs and fills revision-8 init data. For older/new-comm revisions it fills revision-7 init fields, adapter FIB physical address, host physical memory page count, max I/O values, init flags, and optional host RRQ address/vector fields. It then aligns the queue area, records the firmware printf buffer, and zeroes it.

Shutdown uses `aac_send_shutdown()`. It checks adapter health, marks `adapter_shutdown` under `ioctl_mutex`, waits up to about 60 seconds for SCSI commands owned by firmware to complete, sends a `VM_CloseAll` container command with a silent timeout, completes/frees the FIB, and returns SRC adapters using MSI/MSI-X back to INTx mode.

## Dependencies
The file depends on firmware synchronous commands `GET_ADAPTER_PROPERTIES` and `GET_COMM_PREFERRED_SETTINGS`, the `aac_adapter_*` operation table, DMA coherent allocation, PCI MSI-X vector allocation, CPU count, SCSI host queue limits, SCSI busy iteration, kernel sleeping/logging APIs, and FIB setup/send/completion helpers. It also depends on SRC register helpers and mode-switch commands declared in `aacraid.h`.

The negotiated values feed Linux SCSI host limits (`can_queue`, `sg_tablesize`, `max_sectors`) and firmware-facing init structures. The coherent memory layout depends on the exact struct sizes and queue constants from `aacraid.h`.

## Integration Points
Hardware-specific adapter init functions call `aac_init_adapter()` after establishing low-level `adapter_ops` and MMIO mappings. `aachba.c` later consumes negotiated fields such as `comm_interface`, `raw_io_interface`, `raw_io_64`, `max_fib_size`, `sg_tablesize`, `sa_firmware`, and `max_msix` when selecting command paths. Transport code consumes `dev->queues`, `dev->host_rrq`, `dev->init`, `dev->printfbuf`, and FIB pools created here.

`aac_send_shutdown()` integrates with the SCSI removal/shutdown path and the ioctl reset path via `adapter_shutdown`. Its wait loop reads `aac_cmd_priv.owner` from active SCSI commands, so command ownership set in `aachba.c` directly affects shutdown draining.

## Risks
The coherent DMA layout is compact and offset-based; errors in size, alignment, host RRQ count, or init-block revision can make firmware read the wrong memory. The alignment calculation assumes `commalign` is a power of two. Negotiated firmware limits directly reduce `host->can_queue`, `sg_tablesize`, and `max_sectors`; wrong interpretation can cause command overflows or poor performance.

Interrupt mode selection has fallback behavior from MSI-X to INTx and special cases for S6 and sync mode. Incorrect `max_msix` or `vector_cap` can mispartition response queues. Shutdown waits only for commands marked `AAC_OWNER_FIRMWARE`; commands with stale owner state may be missed or delay shutdown. `aac_send_shutdown()` changes adapter state before sending `VM_CloseAll`, so later management operations are intentionally blocked.

## Test/Build Signals
Build signals include clean compilation with PCI MSI-X, DMA coherent allocation, SCSI host, completion, delay, and MM helpers. Static review should verify queue sizes, init-structure revisions, host RRQ sizing for each communication type, and DMA address truncation for old init fields.

Runtime signals include successful `GET_ADAPTER_PROPERTIES` and `GET_COMM_PREFERRED_SETTINGS`, expected logs for communication type selection, valid `host->can_queue`/`sg_tablesize`/`max_sectors`, successful coherent communication allocation, working MSI-X or INTx fallback, FIB pool setup success, clean shutdown after firmware-owned commands drain, and no outstanding-command errors during removal.
