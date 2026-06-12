# Research: sources/linux/drivers/crypto/caam/caamalg_qi2.c

## Purpose
`caamalg_qi2.c` is the DPAA2/DPSECI-backed CAAM algorithm driver that exposes asynchronous `skcipher`, `aead`, and `ahash` implementations through the Linux crypto API. It bridges crypto requests onto the DPAA2 queue interface by building flow contexts and frame lists, enqueueing them to the SEC engine, and completing them from NAPI-driven dequeue processing.

## Important APIs/Data Structures
- `struct caam_ctx`: per-transform state for symmetric ciphers and AEAD; owns flow contexts, key material, DMA addresses, descriptor metadata, and optional XTS fallback tfm.
- `struct caam_hash_ctx`, `struct caam_hash_state`, `struct caam_export_state`: DPAA2-specific ahash transform and request state, including flow contexts, buffered partial blocks, saved CAAM context, and exported/imported state.
- `struct caam_request`: generic DPAA2 request envelope containing frame-list entries, selected flow context, completion callback, opaque context, and request-specific extended descriptor.
- `struct aead_edesc`, `struct skcipher_edesc`, `struct ahash_edesc`: software-extended descriptors holding DMA-mapped scatter-gather tables and ancillary mapped state such as IVs or assoclen.
- `dpaa2_caam_enqueue()`: exported enqueue primitive that maps the frame list, checks congestion state, submits to the DPAA2 TX FQ, and returns `-EINPROGRESS` on normal async submission.
- Crypto API entry points: `aead_encrypt/decrypt`, `skcipher_encrypt/decrypt`, `ahash_init/update/final/finup/digest/export/import`, plus `setkey` and authsize handlers.
- DPAA2 lifecycle functions: `dpaa2_caam_probe/remove`, `dpaa2_dpseci_setup/bind/enable/disable`, `dpaa2_dpseci_dpio_setup/free`, NAPI poll and dequeue helpers.

## Control Flow
- Probe starts in `dpaa2_caam_probe()`: allocate driver private state, create the hot-path `qi_cache`, obtain an MC portal, allocate per-CPU data, configure the DPSECI object, register DPIO notifications, bind RX queues, enable the device, and register supported symmetric/hash algorithms based on `sec_attr`.
- Per-transform initialization (`caam_cra_init_*`, `caam_hash_cra_init`) DMA-maps flow-context storage, configures algorithm types, allocates fallback tfms where required, and constructs shared descriptors once keys and auth parameters are valid.
- Request submission for AEAD/skcipher allocates an extended descriptor, maps scatterlists/IV/link tables, fills `struct caam_request`, and calls `dpaa2_caam_enqueue()`. Completion lands in `aead_*_done` or `skcipher_*_done`, which decode status, unmap DMA, update IV state when needed, free edesc objects, and complete the crypto request.
- Hash requests use a small state machine. `ahash_init()` seeds function pointers to “first request” handlers. `ahash_update_first()` decides whether enough data exists to submit hardware work or only buffer partial blocks; later requests transition to `*_ctx` or `*_no_ctx` handlers. Final/digest paths either submit combined data or finish from buffered state. `ahash_done*` callbacks restore result/context and update retained tail bytes.
- Dequeue processing is NAPI-driven: the notification callback schedules NAPI, `dpaa2_dpseci_poll()` pulls response FQs, `dpaa2_caam_store_consume()` iterates dequeued frames, and `dpaa2_caam_process_fd()` resolves the original `caam_request` from FD address, unmaps the frame list, and dispatches the stored callback.
- Removal unwinds registrations, disables NAPI/DPSECI, frees per-CPU networking scaffolding, destroys DPIO state, and tears down the cache.

## Dependencies
- Local CAAM support headers: `compat.h`, `regs.h`, `desc_constr.h`, `caamalg_desc.h`, `caamhash_desc.h`, `error.h`, `key_gen.h`, `sg_sw_qm2.h`, `sg_sw_sec4.h`, `dpseci-debugfs.h`, `dpseci_cmd.h`.
- DPAA2/MC infrastructure: `dpseci.h`, `linux/fsl/mc.h`, `soc/fsl/dpaa2-io.h`, `soc/fsl/dpaa2-fd.h`, queue notification/store APIs, MC portal APIs, and IOMMU translation.
- Linux crypto API internals for `skcipher`, `aead`, `ahash`, fallback transforms, request sizing, and completion.
- DMA and scatterlist helpers for mapping request buffers and per-request metadata into hardware-visible tables.

## Integration Points
- Registers many `/proc/crypto` algorithms through `crypto_register_skcipher`, `crypto_register_aead`, and `crypto_register_ahash`.
- Exports `dpaa2_caam_enqueue()` for users in this driver stack to place requests onto the DPAA2 SEC queues.
- Uses descriptor constructors from `caamalg_desc.*` and `caamhash_desc.*` to populate shared descriptors embedded in flow contexts.
- Depends on DPSECI object capabilities (`sec_attr`, queue counts, congestion support) to decide which algorithms and queue topology are usable.
- Hooks into per-CPU NAPI and DPIO services instead of direct job rings, which is the major architectural distinction from the non-QI CAAM drivers.

## Risks
- DMA lifetime is intricate: every request type has multiple optional mappings (src, dst, IV, assoclen, context, SG tables, frame list), so error paths are easy places for leaks or double unmaps.
- `dpaa2_caam_enqueue()` collapses most enqueue failures to `-EIO` after unmapping, which can obscure the underlying transport cause outside debug logs.
- XTS handling contains hardware-era and IV-content based fallback decisions; regressions here can silently route work to software or mishandle unsupported keys.
- Hash state handling relies on correct function-pointer transitions and partial-block buffering; XCBC/CMAC special-casing is particularly sensitive because it intentionally withholds the last block.
- Probe-time registration is capability-gated. Misreading `sec_attr` would expose unsupported algorithms or suppress valid ones.

## Test/Build Signals
- Built as an `fsl_mc_driver` module via `module_fsl_mc_driver(dpaa2_caam_driver)`.
- Observable runtime success signals include info logs for registered algorithms and successful NAPI dequeue/completion activity.
- Functional coverage should include async enqueue/completion for AEAD/skcipher/ahash, congestion backpressure returning `-EBUSY`, XTS fallback cases, export/import hashing state, and probe/remove cycles on systems with varying `sec_attr` capabilities.
