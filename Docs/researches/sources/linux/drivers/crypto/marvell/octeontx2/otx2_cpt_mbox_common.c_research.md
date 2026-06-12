# Research: sources/linux/drivers/crypto/marvell/octeontx2/otx2_cpt_mbox_common.c

## Purpose
This file centralizes common CPT mailbox transactions shared by PF/VF/LF code. It wraps mailbox allocation, send/wait sequencing, AF register read/write requests, LF resource attach/detach, MSI-X offset fetch, LF reset, and CN10K local-LMT setup into reusable helpers.

## Important APIs/data structures
- `otx2_cpt_send_mbox_msg()`: sends one mailbox batch and normalizes timeout/error reporting.
- `otx2_cpt_send_ready_msg()`: sends `MBOX_MSG_READY` during PF/VF bring-up.
- `otx2_cpt_add_write_af_reg()`, `otx2_cpt_read_af_reg()`, `otx2_cpt_write_af_reg()`: build or execute `MBOX_MSG_CPT_RD_WR_REGISTER` transactions.
- `otx2_cpt_attach_rscrs_msg()` / `otx2_cpt_detach_rsrcs_msg()`: request LF attachment state changes.
- `otx2_cpt_msix_offset_msg()`: asks AF/PF for per-LF MSI-X vector offsets and validates they are not `MSIX_VECTOR_INVALID`.
- `otx2_cpt_sync_mbox_msg()`: drains all queued mailbox messages and checks responses.
- `otx2_cpt_lf_reset_msg()`: requests LF reset by slot number.
- `otx2_cpt_lmtst_tbl_setup_msg()`: programs AF with the local LMT IOVA for CN10K-style LMTST.
- Uses mailbox message types like `struct cpt_rd_wr_reg_msg`, `struct rsrc_attach`, `struct rsrc_detach`, `struct msix_offset_rsp`, `struct cpt_lf_rst_req`, and `struct lmtst_tbl_setup_req`.

## Control flow
- Most helpers follow the same pattern: allocate a request/response slot with `otx2_mbox_alloc_msg_rsp()`, populate header and payload, then call `otx2_cpt_send_mbox_msg()`.
- AF register reads use a two-step pattern: queue a read request with a return pointer, then send the batch.
- Attach/detach helpers rely on mailbox response processing elsewhere to flip `lfs->are_lfs_attached`; they validate that side effect after the send returns.
- `otx2_cpt_sync_mbox_msg()` is the batching path: it skips empty mailboxes, sends pending messages, waits for a response, then validates the response block with `otx2_mbox_check_rsp_msgs()`.

## Dependencies
- Depends on `otx2_cpt_common.h` for mailbox types, message IDs, and helpers.
- Depends on `otx2_cptlf.h` for `struct otx2_cptlfs_info`.
- Relies on mailbox ownership/response handlers in PF/VF-specific mailbox files to populate response data and update LF state flags.

## Integration points
- `otx2_cptlf.c` uses the AF register helpers, LF attach/detach, MSI-X offset query, and LF reset.
- `otx2_cptpf_main.c` and `otx2_cptvf_main.c` use `otx2_cpt_send_ready_msg()` during probe.
- CN10K LMT setup flows call `otx2_cpt_lmtst_tbl_setup_msg()`.
- PF/VF mailbox response handlers must populate `lfs->are_lfs_attached`, `lf[].msix_offset`, and readback register values for these helpers to succeed.

## Risks
- The attach/detach and MSI-X helpers assume response-side state mutation already happened; if mailbox processing lags or is incorrect, the helpers return confusing validation failures.
- `otx2_cpt_send_mbox_msg()` collapses non-timeout mailbox errors to `-EFAULT`, which loses AF-specific error detail.
- AF register reads store result through a caller-provided pointer embedded in the mailbox request; misuse would corrupt memory.

## Test/build signals
- Build signal: exports are namespaced with `EXPORT_SYMBOL_NS_GPL`, so shared-module linkage depends on these helpers compiling and exporting correctly.
- Runtime signal: PF/VF probe, LF attach, interrupt registration, and CN10K LMT setup all fail quickly if these mailbox helpers misbehave.
