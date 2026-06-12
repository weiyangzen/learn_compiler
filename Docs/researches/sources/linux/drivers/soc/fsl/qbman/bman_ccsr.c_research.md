# Research: sources/linux/drivers/soc/fsl/qbman/bman_ccsr.c

## Purpose
Initializes the DPAA1 BMan global CCSR block, configures private FBPR memory, handles BMan error interrupts, determines IP revision, and seeds the BPID allocator.

## Important APIs/Data Structures
Exports `bman_ip_rev` and `bman_is_probed()`. Internal state includes `bm_ccsr_start`, FBPR address/size, probe status, cleanup-required flag, and `bm_bpalloc` gen_pool. Error masks describe invalid commands, watermarks, ECC, and pool state changes.

## Control Flow
Probe maps CCSR registers, reads IP revision, initializes reserved private memory through `qbman_init_private_mem()`, programs FBPR BAR/BARE/AR unless already configured, requests the shared error IRQ, clears/disables selected error bits, creates the BPID gen_pool, seeds the pool count based on revision, and marks BMan probed.

## Dependencies
Depends on platform resources, reserved-memory helper in `dpaa_sys.c`, big-endian CCSR MMIO access, IRQ support, and generic allocator.

## Integration Points
Portal probing defers until `bman_is_probed()` succeeds. `bman.c` uses `bm_bpalloc`, revision constants, and cleanup flags to allocate/release pools and drain stale state.

## Risks
Reinitializing with a different FBPR BAR is rejected. Already-configured BMan sets cleanup-required for kexec-like cases. Revision detection changes available BPID count, so unknown revisions fail probe.

## Test/Build Signals
Boot should identify a supported BMan revision, configure FBPR memory, register the error IRQ, and seed BPIDs. Error interrupt tests should log ratelimited hardware error names.
