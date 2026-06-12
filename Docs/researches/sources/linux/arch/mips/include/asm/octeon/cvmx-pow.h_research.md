# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-pow.h

## Purpose
`cvmx-pow.h` is the behavioral interface to Octeon's POW unit, the hardware work scheduler and tag-ordering engine. It wraps raw POW loads/stores into inline helpers for getting work, switching tags, descheduling work, submitting new work, and inspecting internal POW state.

## Important APIs/data structures
- `enum cvmx_pow_tag_type` defines the four core POW states: `ORDERED`, `ATOMIC`, `NULL`, and `NULL_NULL`.
- `cvmx_pow_wait_t` selects blocking vs non-blocking work requests.
- `cvmx_pow_tag_op_t` enumerates all store-side POW commands such as `SWTAG`, `SWTAG_FULL`, `DESCH`, `ADDWQ`, `SET_NSCHED`, and `CLR_NSCHED`.
- `cvmx_pow_tag_req_t` is the encoded 64-bit command payload for POW stores.
- `cvmx_pow_load_addr_t`, `cvmx_pow_tag_load_resp_t`, `cvmx_pow_tag_store_addr_t`, and `cvmx_pow_iobdma_store_t` describe POW load/store address formats and responses.
- Key inline APIs are `cvmx_pow_get_current_tag()`, `cvmx_pow_get_current_wqp()`, `cvmx_pow_work_request_sync*()`, `cvmx_pow_work_request_async*()`, `cvmx_pow_work_response_async()`, `cvmx_pow_tag_sw*()`, `cvmx_pow_tag_sw_null*()`, `cvmx_pow_tag_sw_desched*()`, `cvmx_pow_desched()`, `cvmx_pow_work_submit()`, `cvmx_pow_set_group_mask()`, and `cvmx_pow_set_priority()`.
- External diagnostics APIs are `cvmx_pow_capture()`, `cvmx_pow_display()`, and `cvmx_pow_get_num_entries()`.

## Control flow
- Work retrieval builds a POW load address, performs `cvmx_read_csr()`, decodes `no_work`, and translates the returned physical WQE pointer with `cvmx_phys_to_ptr()`.
- The synchronous helpers gate requests through `cvmx_pow_tag_sw_wait()`, which polls the hardware switch-complete bit and warns on long stalls.
- Asynchronous requests emit an IOBDMA `SENDSINGLE` into scratch memory, then `cvmx_pow_work_response_async()` waits with `CVMX_SYNCIOBDMA` and reads the scratch slot with `cvmx_scratch_read64()`.
- Tag-switch helpers split between "nocheck" forms that assume the caller already serialized state and checked forms that wait for previous switches before issuing stores.
- `cvmx_pow_work_submit()` is the only helper here that writes back WQE metadata before informing POW; it updates the WQE tag/qos/group fields in memory, executes `CVMX_SYNCWS`, and then issues an `ADDWQ`.
- The file embeds a software tag convention with `cvmx_pow_tag_compose()`, `cvmx_pow_tag_get_sw_bits()`, and `cvmx_pow_tag_get_hw_bits()`.

## Dependencies
- Includes `cvmx-pow-defs.h` for POW CSR addresses and register layouts.
- Includes `cvmx-scratch.h` for async response scratchpad reads.
- Includes `cvmx-wqe.h` for the work queue entry structure and setters.
- Relies heavily on `cvmx.h` primitives such as `cvmx_read_csr()`, `cvmx_write_io()`, `cvmx_send_single()`, `cvmx_ptr_to_phys()`, `cvmx_phys_to_ptr()`, `cvmx_get_cycle()`, and cache/ordering macros from `cvmx-asm.h`.
- Uses model checks through `OCTEON_IS_MODEL()` when configuring priorities.

## Integration points
- Packet-processing code calls the work request helpers to receive WQEs from POW and uses tag-switch APIs to maintain ordering semantics across critical sections.
- The header expects the caller to pair it with `cvmx_wqe` field handling, especially when submitting or retagging work.
- POW group mask and priority helpers connect per-core scheduling policy to the `CVMX_POW_PP_GRP_MSKX` CSR family.
- Debugging and tooling can snapshot POW state through `cvmx_pow_capture()` and render it through `cvmx_pow_display()`.

## Risks
- The file documents illegal transitions explicitly: switching from `NULL` with the wrong API, switching to `NULL` with the wrong API, or operating from `NULL_NULL` can deadlock or leave hardware state inconsistent.
- Some helpers intentionally do not update the in-memory WQE copy; code that assumes DRAM mirrors current POW tag state can become stale.
- `*_nocheck` variants are easy to misuse because they skip switch-complete waits and caller-state validation.
- Async scratch addresses must be 8-byte aligned and managed carefully to avoid overwriting unrelated local scratch data.
- `cvmx_pow_tag_sw_desched*()` documents an Octeon hardware caveat where ORDERED reschedule behavior can degenerate into ATOMIC-like behavior.

## Test/build signals
- This is a header-only control layer with many inline functions; build coverage comes from any translation unit that includes it together with the Octeon CSR/type headers.
- Warning/error paths use `pr_warn()` and `pr_err()` rather than failing compilation, so many correctness checks are runtime-only.
- No standalone tests are defined here, and I did not run a kernel build or POW-specific exercise in this task.
