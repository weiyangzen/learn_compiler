# Research: sources/linux/drivers/crypto/marvell/octeontx2/otx2_cptlf.c

## Purpose
This file implements LF lifecycle and interrupt management for CPT queues. It configures queue timing/coalescing, engine-group access, queue priority, optional context-length override, interrupt registration, IRQ affinity, and the attach/init/shutdown sequence for one or more LFs.

## Important APIs/data structures
- `otx2_cptlf_init()`: main LF bring-up path.
- `otx2_cptlf_shutdown()`: main LF teardown path.
- `otx2_cptlf_register_misc_interrupts()` / `otx2_cptlf_register_done_interrupts()`: bind MSI-X handlers and enable LF interrupt sources.
- `otx2_cptlf_unregister_misc_interrupts()` / `otx2_cptlf_unregister_done_interrupts()`: inverse teardown.
- `otx2_cptlf_set_irqs_affinity()` / `otx2_cptlf_free_irqs_affinity()`: distribute LF vectors across CPUs.
- Internal helpers configure AF-visible LF control registers: `cptlf_set_pri()`, `cptlf_set_eng_grps_mask()`, `cptlf_set_ctx_ilen()`.
- Interrupt handlers: `cptlf_misc_intr_handler()` and `cptlf_done_intr_handler()`.

## Control flow
- `otx2_cptlf_init()` validates device pointers, seeds per-slot LF metadata, requests LF resources through mailbox, allocates instruction queues, initializes queue hardware, programs group mask/priority, optionally writes `ctx_ilen`, then returns the LF set ready for higher-level software initialization.
- Hardware init uses `cptlf_hw_init()` to disable queues, program base and size, tune done interrupt coalescing (`CPT_TIMER_HOLD`, `CPT_COUNT_HOLD`), and re-enable execution/enqueue.
- Done interrupts read `OTX2_CPT_LF_DONE`, acknowledge the count, and schedule tasklet-based completion processing through `lf->wqe`.
- Misc interrupts decode hardware fault conditions and acknowledge the relevant bit.
- Shutdown reverses the hardware/resource path: disable queues, free instruction queues, detach LF resources, and clear `lfs_num`.

## Dependencies
- Uses `otx2_cpt_common.h` for read/write helpers and mailbox wrappers.
- Uses `otx2_cptlf.h` inline queue helpers and LF data structures.
- Uses `rvu_reg.h` register/block definitions.
- Depends on PF/VF mailbox response handlers to populate `lfs->are_lfs_attached` and LF MSI-X offsets.

## Integration points
- PF inline-IPsec setup and VF crypto setup both call `otx2_cptlf_init()`.
- VF software completion path depends on `cptlf_done_intr_handler()` scheduling tasklets with valid `lf->wqe`.
- CN10K queue enable path relies on `otx2_cptlf_set_ctx_flr_flush()` for errata mitigation.
- IRQ affinity helpers tie into CPU-local queue usage expected by `otx2_cptvf_algs.c`.

## Risks
- `cptlf_done_intr_handler()` assumes `lf->wqe` exists; missing software initialization downgrades completions into logged IRQ failures.
- Group/priority/context configuration is mailbox-mediated via AF registers; failures after queue allocation require careful unwind, which the init path handles.
- Timeout-based queue disable in `otx2_cptlf_do_disable_iqueue()` warns but does not hard-fail, so shutdown can continue with residual in-flight work.
- `otx2_cptlf_shutdown()` only handles hardware/resource teardown; VF-specific software teardown must happen before calling it.

## Test/build signals
- Successful LF init is visible through acquired resources, valid MSI-X offsets, and registered IRQs.
- Completion processing depends on done interrupts firing and tasklets being scheduled.
- Runtime warnings about pending instructions or inflight count timeouts are the main signal for queue quiesce issues.
