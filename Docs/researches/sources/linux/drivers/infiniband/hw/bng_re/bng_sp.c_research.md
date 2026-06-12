# Research: sources/linux/drivers/infiniband/hw/bng_re/bng_sp.c

## Purpose
`bng_sp.c` implements slow-path device attribute discovery for the `bng_re` RoCE driver. It queries firmware for function capabilities, normalizes firmware limits into `struct bng_re_dev_attr`, records firmware version bytes, and detects PCIe atomic-request capability.

## Important APIs/Data Structures
- `bng_re_get_dev_attr(struct bng_re_rcfw *rcfw)` is the exported entry point in this file.
- `struct bng_re_dev_attr` is populated through `rcfw->res->dattr`.
- `cmdq_query_func` and `creq_query_func_resp_sb` carry the query request and side-buffer response.
- `struct bng_re_rcfw_sbuf` wraps the coherent DMA response side buffer.
- `bng_re_query_version()` sends `CMDQ_BASE_OPCODE_QUERY_VERSION` and writes the four firmware version bytes.
- `bng_re_is_atomic_cap()` reads PCIe `PCI_EXP_DEVCTL2` and tests `PCI_EXP_DEVCTL2_ATOMIC_REQ`.

## Control Flow
`bng_re_get_dev_attr()` prepares a query-function command, allocates an aligned coherent side buffer, sets `req.resp_size`, sends the message through `bng_re_rcfw_send_message()`, and then copies little-endian firmware fields into host-order driver attributes. It adjusts several reported values before exposing them: QP count is incremented to account for QP1, QP RD atomic limits are capped at `BNG_RE_MAX_OUT_RD_ATOM`, QP WQE count is capped for variable WQE mode, SGEs are capped at `BNG_VAR_MAX_SGE`, and software GID table size is at most twice the hardware GID count but not above `BNG_RE_NUM_GIDS_SUPPORTED`. It conditionally extends SRQ count when `dev_cap_flags2` advertises max-SRQ extension support, queries firmware version, unpacks `tqm_alloc_reqs` bytes from little-endian words, records max DPI, detects atomic support, and always frees the DMA buffer on exit.

## Dependencies
The file depends on kernel PCI and DMA APIs, `bng_fw.h` command/response layouts, `bng_res.h` resource ownership, `bng_sp.h` attribute definitions, and `bng_tlv.h` command accessor support. It calls RCFW helpers for command preparation, message filling, and message submission.

## Integration Points
The resulting `dattr` object feeds upper-layer capability reporting and resource sizing elsewhere in the driver. The firmware version array is later suitable for user-visible device/version reporting. Atomic capability determines whether upper layers should advertise RDMA atomic support.

## Risks
- Attribute correctness depends on firmware side-buffer layout matching `creq_query_func_resp_sb`.
- The TQM unpacking loop assumes `BNG_MAX_TQM_ALLOC_REQ` is divisible by four.
- Query-version failure is silently ignored, leaving version bytes unchanged.
- Incorrect caps can over-advertise resources and cause later QP/CQ/SRQ creation failures.
- PCIe atomic capability is inferred from requester enablement, so platform or firmware restrictions outside that bit would not be captured here.

## Test/Build Signals
Build coverage comes from compiling the `bng_re` driver against the firmware HSI headers. Runtime validation needs probe-time firmware query success, coherent DMA allocation/free checks, and capability sanity checks through RDMA device queries and resource creation paths.
