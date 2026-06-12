# Research: sources/linux/drivers/scsi/elx/libefc_sli/sli4.h

## Purpose

`sli4.h` is the common SLI-4 hardware contract header for the Broadcom/Emulex EFC driver. It defines register offsets, bit masks, queue entry formats, mailbox command payloads, WQE/CQE layouts, SLI_CONFIG common command structures, resource/state containers, inline register/doorbell helpers, and public function prototypes implemented by `sli4.c`.

The header is both an ABI map to SLI-4 firmware and the local API surface used by the rest of the driver. Most structures are hardware-facing and encode exact little-endian field layouts for mailbox, queue, completion, and Fibre Channel work entries.

## Important APIs/data structures

- Register definitions cover SLI interface discovery (`SLI4_INTF_REG`), ASIC ID, bootstrap mailbox, SLI port control/status/error, queue doorbells, and PHY device control.
- Inline doorbell helpers format EQ/CQ/MQ/RQ/WQ doorbell writes for legacy and IF_TYPE 6 register layouts: `sli_format_eq_db_data()`, `sli_format_cq_db_data()`, `sli_format_if6_eq_db_data()`, `sli_format_if6_cq_db_data()`, `sli_format_mq_db_data()`, `sli_format_rq_db_data()`, and WQ formatting helpers.
- `struct sli4_dmaaddr`, `struct sli4_bde`, `struct sli4_sge`, DIF seed SGEs, and LSP SGEs define DMA address and scatter-gather descriptors used by WQEs and mailbox commands.
- Queue and completion formats include `struct sli4_eqe`, `struct sli4_mcqe`, `struct sli4_acqe`, FC work completions, async receive completions, optimized write completions, XRI aborted completions, and queue type/entry enums.
- SLI_CONFIG common command structures cover queue creation/destruction, EQ delay modification, NOP, resource extent info, SLI4 parameters, port names, object operations, dump location, feature setting, watchdog, DMTF CLP, link reconfiguration, transceiver data, and function configuration.
- Mailbox command structures cover config link, dump, init link/VFI/VPI, post/release XRI, read config/NV parameters/revisions/service parameters/topology, FCFI/RPI/VFI/VPI registration and unregistration, auto transfer ready, read status, and link stats.
- WQE layouts cover generic, abort, ELS request/response, FCP initiator command/read/write, FCP target receive/continue receive/response/send, generic request, send frame, transmit sequence, requeue XRI, and BLS response operations.
- `struct sli4_queue` represents one host queue with DMA memory, lock, current index, queue size/count, firmware ID, doorbell address, phase, processing limits, and MQ-specific read index or flags.
- `struct sli4_params`, `struct sli4_queue_info`, `struct sli4_extent`, and `struct sli4` hold negotiated firmware capabilities, queue limits, resource extent maps, persistent controller identity, callback pointers, bootstrap mailbox DMA, and VPD data.
- Public prototypes expose lifecycle, mailbox command construction, queue allocation/read/write/free, completion parsing, WQE construction, resource allocation, dump/reset checks, and FC helper functions.

## Control flow

Although this header has little executable control flow, it shapes runtime flow through inline helpers and typed contracts. Driver code reads registers with `sli_reg_read_status()`, `sli_reg_read_err1()`, and `sli_reg_read_err2()`, checks `sli_fw_error_status()`, formats doorbells with the inline queue helpers, and fills SLI_CONFIG request headers with `sli_cmd_fill_hdr()`.

Capability-driven flow is represented in data. `struct sli4_params` determines whether code uses pre-registered SGLs, high login mode, performance hints, WQ ID association, specific queue-create versions, T10 DIF capability, and header templates. `struct sli4_queue_info` records max queue counts, entry limits, count masks, and page counts for queue sizing decisions.

CQE/RQE flow is encoded through completion code enums and typed completion structures. Runtime code reads the completion-code byte, casts to the matching structure, and extracts request tags, RQ IDs, status, placement lengths, XRI/RPI identifiers, and extended status fields.

Resource flow is encoded in `struct sli4_extent`: firmware reports bases and sizes for VFI/VPI/RPI/XRI resources, then runtime allocation maps bitmap indexes to hardware resource IDs.

## Dependencies

This header includes Linux PCI and delay headers, Fibre Channel ELS and frame-service headers, and the local `efc_common.h` header. It depends on kernel integer types, endian annotation types, DMA address handling, `readl()`/`writel()`, bit operations, and Fibre Channel constants such as ELS opcodes and FC IDs.

It is tightly coupled to `sli4.c`, which implements the declared prototypes and fills or parses the structures. It is also consumed by surrounding EFC modules that need SLI queue, WQE, CQE, mailbox, and resource definitions.

## Integration points

The main integration point is `struct sli4`, which carries the controller state shared between setup, queue management, mailbox command generation, WQE construction, completion parsing, and teardown.

The function prototypes are the driver-facing API surface. Upper layers do not need to know every hardware bitfield; they call helpers such as `sli_cmd_reg_rpi()`, `sli_fcp_iread64_wqe()`, `sli_queue_alloc()`, `sli_cq_parse()`, or `sli_resource_alloc()` and pass typed parameters defined in this header.

The header integrates with the Linux SCSI/Fibre Channel stack through FC ELS constants, Fibre Channel IDs, SCSI/FCP WQE formats, and link event structures that normalize hardware link attention into driver callbacks.

## Risks

Most structures in this header are firmware ABI layouts. Changing field order, width, packing assumptions, masks, or endian types can silently break hardware communication even if the code still compiles.

Many macros encode hardware limits and command-specific bit positions. Reusing a mask in the wrong command version, especially between V0/V1/V2 queue-create structures or IF_TYPE-specific doorbells, can create malformed commands.

Inline helpers assume valid `struct sli4` register mappings and queue IDs. Calling them before setup, after teardown, or with the wrong IF_TYPE/register BAR selection can write to the wrong MMIO location.

Several structures use unions, flexible arrays, variable payload length macros, and request-length calculations. Any mismatch between allocation size and payload length can cause truncated mailbox commands or overwrite adjacent payload memory.

## Test/build signals

A successful build should show that `sli4.c` and all consumers agree with the prototypes, structure names, enum values, and helper signatures in this header. Warnings around incompatible pointer types, missing declarations, or endian conversions are high-signal because the header is hardware-facing.

Runtime validation should cover controller setup, queue creation across supported sizes, mailbox command completion, WQE submission, CQE parsing, and link event delivery. Header-specific regressions often surface as firmware mailbox bad status, invalid completions, queue doorbells that do not advance, or link/IO operations timing out.

Static inspection should pay special attention to `SLI4_RQST_PYLD_LEN*` calculations, queue entry byte sizes, command version constants, and IF_TYPE 6 versus non-IF_TYPE 6 register definitions.
