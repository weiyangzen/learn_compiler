# Research: sources/linux/drivers/crypto/marvell/octeontx2/otx2_cptvf_main.c

## Purpose
This file is the top-level VF driver lifecycle manager. It probes the CPT VF PCI function, brings up PF/VF mailbox transport, negotiates engine groups and LF limits with the PF, initializes owned LFs and their software queues/tasklets/interrupts, selects hardware ops based on capabilities, registers Linux crypto algorithms, and tears everything down on remove.

## Important APIs/data structures
- Probe/remove entry points: `otx2_cptvf_probe()` and `otx2_cptvf_remove()`.
- Mailbox transport helpers: `cptvf_pfvf_mbox_init()`, `cptvf_pfvf_mbox_destroy()`, `cptvf_register_interrupts()`, `cptvf_enable_pfvf_mbox_intrs()`, `cptvf_disable_pfvf_mbox_intrs()`.
- LF software init/cleanup helpers: `alloc_pending_queues()`, `free_pending_queues()`, `init_tasklet_work()`, `cleanup_tasklet_work()`, `lf_sw_init()`, `lf_sw_cleanup()`.
- LF lifecycle wrappers: `cptvf_lf_init()` and `cptvf_lf_shutdown()`.
- Tasklet trampoline: `cptlf_work_handler()`.

## Control flow
- Probe enables PCI and DMA, maps BARs, records hardware caps, initializes the PF/VF mailbox and its interrupt, sets block address and hardware ops, seeds LF device info, negotiates engine capabilities with the PF, optionally selects CN10K SGv2 formatting based on capability bit 35, initializes CN10K LMT support, and then calls `cptvf_lf_init()`.
- `cptvf_lf_init()` queries the PF for symmetric and asymmetric engine-group numbers and kernel-VF LF limits, attaches that many LFs, fetches MSI-X offsets, initializes pending queues and tasklets, registers LF interrupts, sets IRQ affinity, marks the LF set started, and finally registers Linux crypto algorithms.
- Remove calls `cptvf_lf_shutdown()`, disables mailbox interrupts, destroys the mailbox, frees LMT resources, and clears driver data.
- VF shutdown order is software-first: mark reset state, remove IRQ affinity, disable instruction queues, unregister algorithms, unregister LF IRQs, cleanup software queues/tasklets, free queue memory, detach resources, and clear `lfs_num`.

## Dependencies
- Uses `otx2_cpt_common.h`, `otx2_cptvf.h`, `otx2_cptlf.h`, `otx2_cptvf_algs.h`, `cn10k_cpt.h`, and `rvu_reg.h`.
- Depends on PF mailbox service for ready/caps/group/limits requests.
- Depends on shared LF helpers and VF request-manager/tasklet completion path.

## Integration points
- `otx2_cptvf_mbox.c` performs the actual PF/VF mailbox message handling and fills negotiated state.
- `otx2_cptvf_reqmgr.c` consumes the pending queues and tasklet work created here.
- `otx2_cptvf_algs.c` is only registered after LF init completes successfully.

## Risks
- VF initialization is mailbox-dependent; if PF negotiation succeeds only partially, later LF setup may fail with inconsistent state.
- `cptvf_lf_shutdown()` assumes software cleanup precedes `otx2_cptlf_shutdown()`; other callers must keep that layering.
- The capability bit used to switch to `cn10k_sgv2_info_create` is cached from PF response; stale or wrong caps produce malformed SG formatting.

## Test/build signals
- Build signal: this file registers the VF `pci_driver`.
- Runtime signal: successful VF probe yields mailbox readiness, negotiated engine groups/limits/caps, live LF interrupts, and registered crypto algorithms.
- Failure signals include deferred probe when PF mailbox is unresponsive and logged algorithm-registration or LF-init failures.
