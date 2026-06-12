# Research: sources/linux/drivers/nvme/host/fc.h

## Purpose

`fc.h` is the shared FC-NVME link-service helper header used by the host FC transport and target FC transport. In this subset it provides the host-side transport with aligned LS request/response storage, response formatting helpers, validation error identifiers, readable LS names, and Disconnect Association request formatting/validation.

## Important APIs/Data Structures

- `union nvmefc_ls_requests` groups all supported FC-NVME LS request wire formats: generic word zero, Create Association, Create Connection, Disconnect Association, and Disconnect Connection.
- `union nvmefc_ls_responses` groups supported LS response wire formats: Reject, Create Association ACC, Create Connection ACC, Disconnect Association ACC, and Disconnect Connection ACC.
- `nvme_fc_format_rsp_hdr()` writes a common LS_ACC-style response header with requested-command descriptor metadata.
- `nvme_fc_format_rjt()` formats an LS_RJT payload with reason, explanation, and vendor fields, and returns the response length.
- The `VERR_*` enum and `validation_errors[]` string table provide stable validation outcomes for LS parsing and diagnostics.
- `NVME_FC_LAST_LS_CMD_VALUE` and `nvmefc_ls_names[]` bound and label known FC-NVME LS command values.
- `nvmefc_fmt_lsreq_discon_assoc()` fills an outgoing Disconnect Association LS request and expected ACC response buffers.
- `nvmefc_vldt_lsreq_discon_assoc()` validates a received Disconnect Association request for size, descriptor tags, descriptor lengths, association id descriptor, disconnect command descriptor, and legacy scope field.

## Control Flow

- Callers allocate request/response buffers using the aligned unions, then pass typed members into the inline helpers.
- Response formatting starts with `nvme_fc_format_rsp_hdr()`, which fills common fields and embeds the LS command being answered. `nvme_fc_format_rjt()` extends that with an RJT descriptor and returns `sizeof(struct fcnvme_ls_rjt)`.
- Host-side association teardown calls `nvmefc_fmt_lsreq_discon_assoc()` to populate the outgoing request, including LS command, descriptor list length, association-id descriptor, and disconnect command descriptor.
- Received Disconnect Association handling calls `nvmefc_vldt_lsreq_discon_assoc()` before matching the association id. The function returns `VERR_NO_ERROR` on success or a specific `VERR_*` code for the caller to translate into an FC-NVME reject.

## Dependencies

- FC-NVME protocol types and constants such as `fcnvme_ls_*`, `FCNVME_LS_*`, `FCNVME_LSDESC_*`, `FCNVME_RJT_*`, `fcnvme_lsdesc_len`, and `NVME_FC_LS_TIMEOUT_SEC`.
- Linux endian helpers such as `cpu_to_be32`, `cpu_to_be64`, and typed big-endian fields in the wire structures.
- The host implementation in `fc.c` consumes the validation strings and helper functions when sending Disconnect Association, answering received LS requests, and logging LS validation failures.

## Integration Points

- Outgoing host disconnect flow uses `nvmefc_fmt_lsreq_discon_assoc()` before `nvme_fc_send_ls_req_async`.
- Incoming host LS flow uses `nvmefc_vldt_lsreq_discon_assoc()` and `nvme_fc_format_rjt()` to decide whether to reject or defer acceptance of Disconnect Association.
- LS connect response validation in `fc.c` uses `validation_errors[]` for Create Association/Create Connection ACC diagnostics even though those validators are implemented inline in `fc.c`.
- Target-side FC code can include the same header for symmetric wire-format helpers.

## Risks

- The header defines non-const global string arrays in a header. If included by multiple translation units, each gets its own definition; that is intentional in this tree but easy to misread as an extern declaration.
- Descriptor-length comparisons are exact. Any protocol revision or structure packing change can cause valid peers to be rejected or invalid peers to be accepted if the structure definitions drift.
- The helper ignores `buflen` in `nvme_fc_format_rjt()` except through caller discipline. Callers must pass buffers large enough for `struct fcnvme_ls_rjt`.
- The Disconnect Association validator includes a legacy-scope check on `rsvd8[0]`; changes to FC-NVME layout could make that check stale.

## Test/Build Signals

- Build signal: all including translation units must see the FC-NVME protocol structures and endian helpers before these inline helpers are compiled.
- Runtime signal: invalid LS requests should produce specific validation log strings, and valid Disconnect Association requests should proceed to association matching.
- Wire-format signal: outgoing Reject and Disconnect Association LS buffers should have correct descriptor tags, descriptor lengths, association ids, command codes, and total response lengths.
