# Research: sources/linux/drivers/scsi/be2iscsi/be_cmds.h

## Purpose

`be_cmds.h` is the firmware ABI and command-interface header for the be2iscsi driver. It defines mailbox/MCC WRB formats, completion status fields, firmware opcodes, async event formats, queue context layouts, management command payloads, iSCSI network structures, error codes, and prototypes implemented primarily in `be_cmds.c`.

## Important APIs/Data Structures

- Core command wrappers include `struct be_sge`, `struct be_mcc_wrb`, `struct be_mcc_compl`, and `struct be_mcc_mailbox`.
- Status and doorbell macros define CQE flags, MCC status codes, mailbox doorbell bits, SLI POST stages, and MCC doorbell fields.
- Async event structures include `struct be_async_event_trailer`, `struct be_async_event_link_state`, and `struct be_async_event_sli`.
- Firmware command headers are `struct be_cmd_req_hdr` and `struct be_cmd_resp_hdr`.
- Queue contexts include AMAP layouts for EQ, CQ, MCC, default PDU, and related queue-create requests/responses.
- Network/iSCSI management payloads define IP address formats, interface info, DHCP/static IP commands, default gateway, VLAN, boot target/session records, TCP offload state, and numerous connection invalidation notifications.
- Inline helpers `embedded_payload()` and `nonembedded_sgl()` locate payload regions inside an MCC WRB.

## Control Flow

The header defines the data shapes consumed by command-building flows. Callers allocate or locate a WRB, choose embedded payload or nonembedded SGE mode, fill a request header with subsystem/opcode/length, populate an opcode-specific payload, convert fields as needed, ring a mailbox or MCC doorbell, and parse the matching response or completion fields. Async event structures are interpreted by event-code/type macros after completions arrive.

## Dependencies

This header is included after core be2iscsi types are available from `be.h` and `be_main.h`. It relies on kernel integer types, endian helpers, firmware packing conventions, and many driver-private constants defined in companion headers. Its prototypes reference `struct beiscsi_hba`, `struct be_ctrl_info`, `struct be_queue_info`, `struct hwi_wrb_context`, and `struct be_dma_mem`.

## Integration Points

`be_cmds.c` is the primary implementation consumer. `be_mgmt.c` and `be_iscsi.c` also rely on network/session/offload structures and management command prototypes. Hardware and firmware integration is direct: changes in this header alter binary command layout sent to the adapter.

## Risks

- The header is large and mixes opcodes, layouts, magic values, and prototypes; accidental edits can silently break firmware ABI.
- AMAP bitfield structs encode bit widths using C bitfield-like arrays and offsets consumed by macros in `be.h`; compiler/layout assumptions must remain stable.
- Numerous connection error notification constants are firmware-facing and should not be renumbered.
- The visible file includes many generation-specific variants, so implementations must select the correct version for each chip/firmware combination.

## Test/Build Signals

Build signals include clean compilation of all be2iscsi objects and no missing prototype/type regressions. Runtime signals include firmware accepting queue-create, network, VLAN, cleanup, and connection commands; correct parsing of async link/SLI events; and expected status mapping for both successful and failed MCC completions.
