# Research: sources/linux/drivers/scsi/elx/libefc_sli/sli4.c

## Purpose

`sli4.c` implements the common, transport-independent SLI-4 runtime for the Broadcom/Emulex EFC SCSI Fibre Channel driver. It turns higher-level driver requests into SLI-4 mailbox commands, queue creation/destruction requests, doorbell writes, work queue entries, completion parsing, firmware setup/reset actions, and local resource allocation.

The file is the executable companion to `sli4.h`: it fills the command and WQE structures declared there, submits bootstrap mailbox commands, initializes hardware state from PCI/register discovery, and exposes helpers used by the surrounding EFC driver to manage EQ/CQ/MQ/WQ/RQ queues and Fibre Channel exchanges.

## Important APIs/data structures

- `sli_setup()`, `sli_init()`, `sli_reset()`, `sli_fw_reset()`, and `sli_teardown()` define the lifecycle around PCI register discovery, DMA buffer allocation, firmware readiness, feature negotiation, resource map initialization/cleanup, and firmware reset.
- `sli_config_cmd_init()` is the central SLI_CONFIG builder. It decides whether a command payload is embedded in the bootstrap mailbox or placed in a non-embedded DMA buffer, initializes mailbox headers, records non-embedded PMD state, and returns the payload area for the caller to fill.
- Queue APIs include `__sli_queue_init()`, `__sli_create_queue()`, `sli_queue_alloc()`, `sli_cq_alloc_set()`, `sli_fc_rq_alloc()`, `sli_fc_rq_set_alloc()`, `sli_queue_free()`, `sli_queue_arm()`, and `sli_queue_eq_arm()`. They allocate coherent DMA rings, emit create/destroy mailbox commands, parse firmware queue IDs, and configure doorbell register addresses.
- Queue I/O helpers `sli_wq_write()`, `sli_mq_write()`, `sli_rq_write()`, `sli_eq_read()`, `sli_cq_read()`, and `sli_mq_read()` move entries between host memory and SLI queues, manage indexes, toggle IF_TYPE 6 phase bits, and ring queue doorbells.
- WQE constructors include abort, ELS, FCP initiator, FCP target, CT/generic request, send-frame, BLS response, ELS response, sequence transmit, and XRI requeue builders. They populate BDE/BLP references, class/context fields, XRI/RPI/VPI tags, request tags, transfer lengths, DIF/block-size fields, and optional performance hints.
- Mailbox command builders cover link configuration, link down, dump, transceiver data, link/status reads, init link/VFI/VPI, XRI post/release, NV parameters, topology, FCFI/RPI/VFI/VPI registration and unregistration, resource extent queries, SLI4 parameter reads, object read/write/delete, DMTF CLP, dump location, set features, post SGL pages, and post header templates.
- CQE/EQE parsing APIs include `sli_eq_parse()`, `sli_cq_parse()`, `sli_fc_cqe_parse()`, `sli_cqe_mq()`, `sli_cqe_async()`, `sli_fc_rqe_rqid_and_index()`, `sli_fc_response_length()`, `sli_fc_io_length()`, `sli_fc_els_did()`, and `sli_fc_ext_status()`.
- Local resource helpers `sli_resource_alloc()`, `sli_resource_free()`, and `sli_resource_reset()` manage VFI/VPI/RPI/XRI use bitmaps over extents stored in `struct sli4`.

## Control flow

Initialization starts in `sli_setup()`. It clears the `struct sli4`, stores OS/PCI/register pointers, reads `SLI4_INTF_REG`, validates SLI-4 revision and interface type, determines ASIC family/revision, allocates bootstrap mailbox and VPD DMA buffers, waits for firmware readiness, resets the SLI port, queries requested feature support, and then calls `sli_get_config()`.

`sli_get_config()` sequences the hardware discovery mailbox reads: `sli_get_read_config()`, `sli_get_sli4_parameters()`, `sli_get_ctrl_attributes()`, `GET_PORT_NAME`, `READ_REV`, and `READ_NVPARMS`. These calls populate limits, queue capabilities, SGL parameters, timeout values, WWPN/WWNN, firmware/hardware revisions, BIOS/IPL strings, and extent metadata used by later allocation paths. `sli_init()` then disables unsupported high-login/RX sequence features and negotiates the final feature mask.

Queue allocation follows a consistent pattern. `sli_queue_alloc()` computes entry size, allocates coherent DMA ring memory through `__sli_queue_init()`, creates the correct SLI_CONFIG command for the queue type, submits it through `__sli_create_queue()`, and records the firmware queue ID plus doorbell address. CQ and RQ set creation use non-embedded payload buffers so one mailbox command can create multiple queues and return a base queue ID.

Runtime queue operations write entries into coherent queue memory, ring the queue-specific doorbell, and advance power-of-two indexes. EQ/CQ reads validate entries using either explicit valid-bit clearing or IF_TYPE 6 phase matching, copy entries out, advance the index, and count popped entries for later arm/doorbell updates.

Completion parsing first distinguishes mailbox CQEs, async CQEs, and FC CQEs. FC CQEs dispatch by completion code into WQ completions, RQ receive completions, optimized-write events, XRI aborts, and WQ release events. Link-attention async CQEs are converted into `struct sli4_link_event` and delivered through the registered link callback.

Firmware and dump control flows use register polling. `sli_bmbx_command()` rejects commands when the port status reports error, writes the bootstrap mailbox physical address high/low halves, waits for ready bits, then checks the mailbox completion CQE. `sli_fw_ready()`, `sli_wait_for_fw_ready()`, `sli_sliport_reset()`, `sli_fw_reset()`, `sli_raise_ue()`, `sli_dump_is_ready()`, and `sli_reset_required()` all pivot on SLI port, BMBX, or PHYDEV control/status registers.

## Dependencies

This file includes only `sli4.h`, but through that header it depends on Linux PCI, DMA, delay, endian, bitmap, I/O register, and Fibre Channel definitions. It also relies on local EFC definitions such as `struct efc_dma`, `efc_log_*()` logging helpers, and the SLI-4 structure, enum, and bitfield declarations in `sli4.h`.

The implementation assumes coherent DMA allocation through `dma_alloc_coherent()` and matching `dma_free_coherent()`, MMIO access through `readl()`/`writel()`, PCI config reads through `pci_read_config_dword()`, and kernel time helpers such as `jiffies`, `msecs_to_jiffies()`, `time_before()`, and `usleep_range()`.

## Integration points

The file is integrated with the EFC driver as the hardware abstraction for SLI-4. Upper layers call the exported command builders before mailbox submission, use the queue allocation/write/read helpers for request/completion traffic, and use WQE constructors to submit Fibre Channel operations to WQs.

`sli_callback()` lets higher layers register a link callback. `sli_fc_process_link_attention()` invokes that callback with normalized link status, topology, medium, and speed when FC link async events arrive.

The SLI_CONFIG mailbox path is a major integration point: command constructors write into `sli4->bmbx.virt`, `sli_bmbx_command()` submits to firmware, and response parsing fills queue IDs, config fields, feature flags, and resource extents that later code relies on.

The resource allocation helpers integrate firmware-reported extent bases and sizes with software bitmaps. The returned resource IDs are used by callers constructing VFI/VPI/RPI/XRI operations and WQEs.

## Risks

Many paths return `-EIO` after partially allocated DMA state. Most allocation flows clean up locally, but changes in setup, non-embedded mailbox creation, or queue-set creation can leak DMA memory if new error exits bypass the existing cleanup blocks.

Queue indexing uses `(index + 1) & (length - 1)`, so queue lengths are implicitly expected to be powers of two. Callers or capability parsing must preserve that invariant.

Several APIs rely on firmware-specific size constraints: legal CQ/EQ/WQ page counts, supported RQ buffer ranges, supported link speeds/topologies, embedded mailbox limits, and IF_TYPE-specific doorbells. Relaxing validation without matching firmware support can create invalid mailbox payloads.

Endianness and bitfield packing are critical. Most hardware-facing fields are converted with `cpu_to_le*()`/`le*_to_cpu()`, but future edits must preserve exact field widths and masks because structures map directly to firmware ABIs.

Some WQE paths mutate caller-provided SGE entries, for example changing response SGEs to skip entries in non-pre-registered SGL mode. Callers must not assume SGL contents are immutable across WQE construction.

Resource free does not decrement `n_alloc`, and `sli_resource_free()` silently returns `-EIO` if extent bases were cleared after reset. Code consuming allocation statistics should treat them as diagnostic rather than exact live counts.

## Test/build signals

This file is built only when the surrounding EFC SCSI driver is enabled. Useful build signals are compiler coverage of the many packed hardware structures, endian conversion warnings, missing prototype warnings against `sli4.h`, and successful kernel module build for the driver.

Runtime signals include successful `sli_setup()` feature/config discovery, successful queue creation and destruction mailbox completions, valid EQ/CQ phase behavior under interrupts, correct FC link callback delivery, and clean teardown without DMA leaks.

Focused tests or instrumentation should exercise embedded and non-embedded SLI_CONFIG commands, IF_TYPE 2 versus IF_TYPE 6 doorbell formatting, CQ/RQ set creation, unsupported queue sizes, malformed CQE codes, mailbox timeout/error paths, and reset/teardown after partial initialization.
