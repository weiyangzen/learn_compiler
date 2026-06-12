# Research: sources/linux/drivers/scsi/lpfc/lpfc_bsg.h

## Purpose

`lpfc_bsg.h` defines the LPFC vendor-specific BSG command ABI and the mailbox passthrough layouts shared with BSG management applications. It contains command numbers, request/reply structures, loopback constants, SLI_CONFIG mailbox subcommand formats, bitfield helpers, RAS firmware-log request/reply formats, trunk info fields, and congestion-buffer request fields.

The header intentionally avoids user pointers. Payload buffers are carried through the BSG request and reply scatterlists, while this header describes the fixed control structures embedded in `FC_BSG_HST_VENDOR` commands.

## Important APIs and Data Structures

- Vendor command IDs include CT event registration/get, management response, diagnostic mode and loopback, management revision, mailbox passthrough, link diagnostic test, forced link speed support, RAS log operations, trunk info, and congestion-buffer info.
- CT event structures:
  - `struct set_ct_event`
  - `struct get_ct_event`
  - `struct get_ct_event_reply`
  - `struct send_mgmt_resp`
- Diagnostic structures:
  - `struct diag_mode_set`
  - `struct sli4_link_diag`
  - `struct diag_mode_test`
  - `struct diag_status`
  - loopback constants `DISABLE_LOOP_BACK`, `INTERNAL_LOOP_BACK`, and `EXTERNAL_LOOP_BACK`
- Management revision structures:
  - `struct get_mgmt_rev`
  - `struct MgmtRevInfo`
  - `struct get_mgmt_rev_reply`
  - revision constants `MANAGEMENT_MAJOR_REV` and `MANAGEMENT_MINOR_REV`
- Mailbox passthrough:
  - `BSG_MBOX_SIZE`
  - `struct dfc_mbox_req`
  - SLI_CONFIG layouts for MSE and HBD based non-embedded buffers
  - `struct lpfc_sli_config_mbox`
- Bitfield helpers:
  - `bsg_bf_get_le32()`, `bsg_bf_get()`, `bsg_bf_set_le32()`, `bsg_bf_set()`
- RAS and reporting structures:
  - `struct lpfc_bsg_ras_req`
  - `struct lpfc_bsg_get_fwlog_req`
  - `struct lpfc_bsg_get_ras_lwpd`
  - `struct lpfc_bsg_set_ras_config_req`
  - `struct lpfc_bsg_get_ras_config_reply`
  - `struct lpfc_trunk_info`
  - `struct get_trunk_info_req`
  - `struct get_cgnbuf_info_req`

## Control Flow

This header does not implement control flow, but it drives dispatch in `lpfc_bsg.c`. The first `uint32_t command` in each vendor request selects the handler in `lpfc_bsg_hst_vendor()`. Handlers cast the vendor command bytes to the corresponding structure and validate `job->request_len` and `job->reply_len` before using fields.

For mailbox passthrough, `struct dfc_mbox_req` precedes a mailbox image carried in the BSG request payload. The `extMboxTag` and `extSeqNum` fields implement multi-call sequencing for SLI_CONFIG commands with external buffers. The SLI_CONFIG structures define how `lpfc_bsg.c` interprets embedded versus non-embedded mailbox payloads, how many MSE/HBD buffers are present, and which subsystem/opcode combinations are allowed.

RAS commands use small fixed request structures for configuration and log reads. Larger firmware log and congestion data are copied through the BSG reply payload rather than embedded in the fixed vendor response structure.

## Dependencies

The header depends on kernel-style integer types and endian helpers used by the bitfield macros. It mirrors selected LPFC hardware mailbox structures and bitfield naming conventions from the SLI4 hardware headers, but with `bsg_` helper macros so user-facing code can manipulate the same layout without including inaccessible internal hardware headers.

## Integration Points

- `lpfc_bsg.c` includes this header and uses every command ID in `lpfc_bsg_hst_vendor()`.
- BSG user applications must build request and reply control blocks matching these structures.
- SLI_CONFIG multi-buffer handling in `lpfc_bsg.c` relies on `LPFC_MBX_SLI_CONFIG_MAX_MSE`, `LPFC_MBX_SLI_CONFIG_MAX_HBD`, EMB bits, MSE/HBD length fields, subsystem IDs, and opcode IDs from this header.
- RAS, trunk, forced-link-speed, and congestion-buffer handlers use the reply structures here as their fixed ABI.

## Risks

- This is an ABI header: changing structure layout, command values, field width, or revision constants can break existing management tools.
- Bitfield definitions must remain synchronized with firmware mailbox definitions. A wrong shift, mask, or word field can cause bad DMA descriptors or invalid mailbox commands.
- `BSG_MBOX_SIZE` bounds passthrough payload assumptions in `lpfc_bsg.c`; changing it affects allocation and validation logic.
- Multi-buffer SLI_CONFIG sequencing depends on `dfc_mbox_req.extMboxTag` and `extSeqNum`; ambiguous values or backward-compatible short requests must be handled carefully.
- Some structures use packed hardware-like layouts without explicit packing attributes in this file, so compiler and ABI expectations rely on natural 32-bit field alignment.

## Test and Build Signals

- Build signals include successful compilation of `lpfc_bsg.c` against the command IDs, structures, and bitfield macros here.
- ABI tests should verify that management applications can issue each vendor command with the expected request and reply sizes.
- SLI_CONFIG tests should cover embedded and non-embedded MSE/HBD commands, maximum buffer counts, and rejected subsystem/opcode combinations.
- RAS, trunk, forced-link-speed, and congestion-buffer tests should validate fixed vendor reply structure sizes and payload copy behavior.
