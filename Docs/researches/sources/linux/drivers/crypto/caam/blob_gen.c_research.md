# Research: sources/linux/drivers/crypto/caam/blob_gen.c

## Purpose
`blob_gen.c` implements CAAM blob encapsulation and decapsulation support. It builds a small job descriptor around the CAAM BLOB protocol operation, submits it through a job ring, and exposes init/exit helpers for acquiring a CAAM job-ring device capable of blob generation.

## Important APIs/data structures
- `struct caam_blob_priv` wraps a job-ring `struct device`.
- `struct caam_blob_job_result` stores completion state and translated error code.
- `caam_blob_job_done()` is the asynchronous completion callback for job-ring submissions.
- `check_caam_state()` reads the controller’s MOO/secure-state bits from performance-monitor registers.
- `caam_process_blob()` is the main exported worker for encapsulation/decapsulation.
- `caam_blob_gen_init()` and `caam_blob_gen_exit()` acquire and release blob-capable CAAM job-ring access.
- Descriptor construction uses helpers such as `init_job_desc()`, `append_key()`, `append_fifo_store()`, `append_jump()`, `append_key_as_imm()`, `append_seq_in_ptr()`, `append_seq_out_ptr()`, and `append_operation()`.

## Control flow
Callers first obtain a blob context with `caam_blob_gen_init()`. That function allocates a CAAM job-ring device with `caam_jr_alloc()`, checks the parent controller’s `blob_present` capability bit, and returns either a `caam_blob_priv` wrapper or `-ENODEV`.

`caam_process_blob()` then validates the caller’s `caam_blob_info`, derives whether the operation is encapsulation or decapsulation, adjusts output length, and adds protected-key modifiers when `pkey_info.is_pkey` is set. For protected-key encapsulation, the function may request black key handling and optional EKT/CCM semantics, and validates that input plus hardware overhead stays within `MAX_KEY_SIZE`.

The function allocates a descriptor buffer, DMA-maps input and output buffers, warns if CAAM is not running in secure or trusted mode, then emits the job descriptor. Protected-key encapsulation adds an initial class-1 key load, a FIFO store of the wrapped key, and a jump before the standard blob protocol sequence. The common tail loads the key modifier into class 2, points CAAM at input and output buffers, and appends the blob protocol operation opcode. Submission happens through `caam_jr_enqueue()`. If the enqueue returns `-EINPROGRESS`, the code waits synchronously for the completion callback, translates status via `caam_jr_strstatus()`, updates `info->output_len` on success, unmaps both DMA buffers, and frees the descriptor.

`caam_blob_gen_exit()` simply releases the acquired job ring.

## Dependencies
- CAAM internal headers: `compat.h`, `desc_constr.h`, `desc.h`, `error.h`, `intern.h`, `jr.h`, and `regs.h`.
- Public CAAM/trusted key interfaces from `<soc/fsl/caam-blob.h>` and `<keys/trusted-type.h>`.
- Kernel DMA, completion, device, and bitfield support.

## Integration points
- Exported symbols make this file a service provider for other CAAM consumers, especially trusted-key or protected-key paths.
- Uses generic CAAM job-ring allocation and enqueue services rather than standing alone.
- Depends on controller capability state (`blob_present`) and secure-state reporting from the CAAM parent device.

## Risks
- Buffer-length validation is subtle for protected keys because CCM-protected keys add CAAM-specific overhead beyond the user-visible input size.
- The function uses synchronous waiting on an asynchronous job-ring completion path; misuse in latency-sensitive contexts could matter.
- Security posture depends on the CAAM MOO state: the code only warns when falling back to an insecure test key.
- Descriptor/DMA cleanup is manual and multi-step; any future edit to the error paths could leak mappings or descriptor memory.

## Test/build signals
- The file is only linked when `CONFIG_CRYPTO_DEV_FSL_CAAM_BLOB_GEN` is enabled.
- Debug output includes descriptor, input, and output hex dumps under debug builds, which is valuable for bring-up.
- Return codes distinguish validation errors, DMA mapping failures, missing hardware support, enqueue failures, and CAAM status errors translated through `caam_jr_strstatus()`.
