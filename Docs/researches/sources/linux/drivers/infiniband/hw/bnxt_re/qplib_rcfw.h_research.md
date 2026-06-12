# Research: sources/linux/drivers/infiniband/hw/bnxt_re/qplib_rcfw.h

## Purpose

`qplib_rcfw.h` defines the RCFW command/event transport contract for bnxt_re. It describes command queue elements, command sizing helpers, CREQ layout constants, shadow response entries, command mailbox and CREQ doorbell state, the full `bnxt_qplib_rcfw` channel object, generic command message wrapper, and exported RCFW lifecycle/send APIs.

The header is used by the main driver, qplib fast path, qplib resource manager, and slow-path modules to send firmware commands and receive command completions or async events.

## Important APIs/Data Structures

Important constants define hardware register regions and queue properties: `RCFW_COMM_PCI_BAR_REGION`, `RCFW_COMM_CONS_PCI_BAR_REGION`, `RCFW_COMM_BASE_OFFSET`, `RCFW_COMM_SIZE`, `RCFW_DBR_PCI_BAR_REGION`, `BNXT_QPLIB_CMDQE_MAX_CNT`, `BNXT_QPLIB_CREQE_MAX_CNT`, `BNXT_QPLIB_CREQE_UNITS`, `RCFW_CMD_NON_BLOCKING_SHADOW_QD`, `RCFW_CMD_WAIT_TIME_MS`, `RCFW_MAX_COOKIE_VALUE`, and `RCFW_CMD_IS_BLOCKING`.

Important structures:

- `bnxt_qplib_cmdqe`: 16-byte command queue element.
- `bnxt_qplib_crsbe`: 1024-byte command response side-buffer element.
- `bnxt_qplib_crsqe`: software shadow entry for one command cookie.
- `bnxt_qplib_rcfw_sbuf`: DMA side buffer descriptor for larger responses.
- `bnxt_qplib_qp_node`: QP ID to qplib QP handle mapping for async events.
- `bnxt_qplib_cmdq_mbox`: mapped command queue producer and trigger registers.
- `bnxt_qplib_cmdq_ctx`: command queue hardware queue, mailbox, waitqueue, flags, last-seen time, and sequence number.
- `bnxt_qplib_creq_ctx`: completion/event queue hardware queue, doorbell, stats, tasklet, AEQ handler, ring ID, MSI-X vector, and IRQ metadata.
- `bnxt_qplib_rcfw`: full firmware channel state.
- `bnxt_qplib_cmdqmsg`: generic command wrapper used by all qplib senders.

Important helpers include `bnxt_qplib_rcfw_cmd_prep()`, `bnxt_qplib_cmdqe_npages()`, `bnxt_qplib_cmdqe_page_size()`, `bnxt_qplib_get_cmd_slots()`, `bnxt_qplib_set_cmd_slots()`, `bnxt_qplib_fill_cmdqmsg()`, and `map_qp_id_to_tbl_indx()`.

## Control Flow

The header encodes the command sizing flow used by `qplib_rcfw.c`. Callers prepare the base command with `bnxt_qplib_rcfw_cmd_prep()`, optionally wrap it in `bnxt_qplib_cmdqmsg`, and the sender first calls `bnxt_qplib_get_cmd_slots()` before `bnxt_qplib_set_cmd_slots()`. For non-TLV commands, `cmd_size` starts as bytes and is converted to 16-byte command units. For TLV commands, `total_size` already describes the command units.

Cookie flow is encoded through `RCFW_MAX_COOKIE_VALUE` and `RCFW_CMD_IS_BLOCKING`. The low bits select a CRSQE shadow entry; the high blocking bit marks command completions that should not contribute to waitqueue wakeup accounting.

Async event flow is represented by `aeq_handler_t`, which receives the RCFW channel, the event, and an optional object pointer. The implementation supplies QP/CQ/SRQ object handles by looking up QP IDs with `map_qp_id_to_tbl_indx()`.

## Dependencies

The header includes `qplib_tlv.h` and relies on firmware command structures from `roce_hsi.h`, qplib resource structures such as `bnxt_qplib_res`, `bnxt_qplib_hwq`, `bnxt_qplib_reg_desc`, and `bnxt_qplib_db_info`, plus kernel primitives such as waitqueues, tasklets, atomics, semaphores, spinlocks, PCI devices, and DMA addresses.

It also declares `bnxt_qplib_mark_qp_error()` even though that function is implemented in `qplib_fp.c`, making the RCFW async event layer depend on fast-path QP state mutation.

## Integration Points

`main.c` owns high-level RCFW channel allocation/enabling/disabling and firmware init/deinit sequencing. `qplib_rcfw.c` implements every prototype in this header. Other qplib modules use `bnxt_qplib_fill_cmdqmsg()` and `bnxt_qplib_rcfw_send_message()` as the common firmware command API.

The QP table declared here is allocated by `qplib_res.c` and populated by `qplib_fp.c` QP creation. The CREQ handler uses that table for async QP error notifications.

The register constants tie this layer to PCI BAR layout shared with the Ethernet function and firmware.

## Risks

The command sizing helpers mutate the request command size. Calling `bnxt_qplib_get_cmd_slots()` after `bnxt_qplib_set_cmd_slots()` on non-TLV commands will produce different semantics than expected. Callers and future maintainers must preserve the current ordering.

`map_qp_id_to_tbl_indx()` uses modulo mapping with a reserved final entry for QP1. Collisions are possible by design and are only safe if create/destroy paths manage table entries consistently with firmware QP IDs.

The RCFW flag bits represent persistent firmware/channel state. Misusing `FIRMWARE_INITIALIZED_FLAG`, `FIRMWARE_FIRST_FLAG`, `FIRMWARE_STALL_DETECTED`, or `ERR_DEVICE_DETACHED` can cause commands to be rejected, incorrectly timed out, or treated as successful during recovery.

Constants such as queue depths, CREQ entry sizes, and BAR offsets are hardware ABI. Changes require matching firmware/hardware support.

## Test/Build Signals

Build signals include successful compilation of all modules including this header, especially users of TLV and non-TLV commands, RCFW channel APIs, and QP table mapping.

Runtime validation should show successful command queue and CREQ creation, correct command slot accounting for multi-slot commands, correct side-buffer response sizing, QP1 async handling through the reserved QP table entry, and stable behavior for detach, stall, and IRQ restart cases.
