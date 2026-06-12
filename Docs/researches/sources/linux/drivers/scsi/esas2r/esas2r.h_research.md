# Research: sources/linux/drivers/scsi/esas2r/esas2r.h

## Purpose

`esas2r.h` is the central private header for the ATTO ExpressSAS R6xx RAID controller driver. It connects Linux kernel/SCSI APIs, ATTO ioctl definitions, and the VDA firmware ABI into a single adapter model. The file defines hardware registers, DMA list formats, adapter/request/target state, flash and discovery contexts, public internal function prototypes, and inline helpers used across the listed implementation files.

## Important APIs/Data Structures

- Module-tunable globals such as `sgl_page_size`, `num_sg_lists`, `num_requests`, `num_ae_requests`, `cmd_per_lun`, `can_queue`, `esas2r_max_sectors`, `sg_tablesize`, and `interrupt_mode` define queue depth, DMA resources, and interrupt selection.
- Register macros such as `esas2r_read_register_dword()`, `esas2r_write_register_dword()`, and `esas2r_read_data_byte()` wrap MMIO access to the controller register and data windows.
- Hardware constants define PCI IDs, flash offsets, memory-window addresses, message-unit inbound/outbound list registers, doorbell bits, interrupt bits, and communication-list sizing.
- `struct esas2r_adapter` is the dominant state object. It owns target database entries, PCI/MMIO pointers, flags, locks, request queues, DMA memory descriptors, communication lists, NVRAM, discovery and flash contexts, interrupt state, timer/tasklet state, sysfs buffers, firmware event queue, and power/reset state.
- `struct esas2r_request` wraps one VDA request, its DMA allocation, response data, sense buffer, S/G list ownership, timeout, target id, callbacks, state, and SCSI/task-management linkage.
- `struct esas2r_target` represents a front-end target and tracks virtual/physical IDs, SAS address, block/interleave properties, state transitions, pass-through flag, and cached LU event data.
- `struct esas2r_sg_context` abstracts scatter/gather construction and can point either at VDA SGE chains or PRD chains depending on firmware mode.
- `struct esas2r_flash_context` and `struct esas2r_disc_context` hold multi-step flash and discovery state machines between asynchronous request completions.
- Inline helpers include request initialization/destruction, S/G context setup, chip interrupt enable/disable, tasklet scheduling, heartbeat state, local reset staging, interrupt-pending detection, AE request posting, and completion-list draining.

## Control Flow

The header encodes most driver control states as flags and small enums. Requests are initialized by `esas2r_rq_init_request()`, placed in the adapter request table by handle, posted through `esas2r_start_request()` or local variants, completed through callbacks, and destroyed by `esas2r_rq_destroy_request()`. Interrupt control flows through `esas2r_adapter_interrupt_pending()`, which latches interrupt status, masks chip interrupts, and causes either a tasklet or direct MSI processing to drain responses. Reset and discovery control is coordinated by adapter flags such as `AF_CHPRST_PENDING`, `AF_DISC_PENDING`, `AF_DISC_IN_PROG`, `AF_PORT_CHANGE`, `AF_FLASHING`, and `AF_DEGRADED_MODE`.

## Dependencies

The header depends on Linux kernel headers for PCI, DMA, SCSI host integration, timers, workqueues, interrupts, module support, and allocation. It includes `esas2r_log.h`, `atioctl.h`, and `atvda.h`; from the listed subset, `atvda.h` provides the VDA firmware structures that are embedded in request and response handling. All listed `.c` files depend on this header for shared definitions.

## Integration Points

- `esas2r_init.c` allocates and initializes `struct esas2r_adapter`, DMA memory descriptors, request tables, communication lists, NVRAM, and interrupt mode.
- `esas2r_io.c` uses the request queue fields, S/G context, inbound list descriptors, and adapter flags to post commands.
- `esas2r_int.c` uses interrupt masks, completion lists, request callbacks, async event definitions, and reset flags.
- `esas2r_disc.c` uses `esas2r_disc_context`, `esas2r_target`, and shared request helpers to discover RAID and pass-through targets.
- `esas2r_flash.c` uses flash/NVRAM structures, flash context state, register access, and heartbeat/flash lock flags.

## Risks

- The adapter flag set is dense and cross-cutting; incorrectly setting or clearing one flag can block I/O, discovery, interrupts, or reset recovery.
- `esas2r_rq_init_request()` assumes the request-table slot for the VDA handle is empty and calls `esas2r_bugon()` otherwise, so request lifetime mismatches can cascade.
- Inline interrupt masking uses atomic counters; unbalanced enable/disable paths can leave chip interrupts permanently disabled or enabled during unsafe phases.
- The same `general_req` is reused for initialization, discovery, flash/NVRAM, and polling-style operations, so callback and `interrupt_cx` cleanup are critical.
- S/G list construction is selected through `a->build_sgl`; firmware API detection must set `AF_LEGACY_SGE_MODE`, `max_vdareq_size`, and the builder consistently.

## Test/Build Signals

There are no tests in the header. Strong compile-time signals are broad: any signature mismatch in this file affects all listed implementation files. Runtime coverage requires driver initialization, interrupt handling, SCSI I/O, discovery, flash/NVRAM, and reset paths because the central data structures are shared by all of them.
