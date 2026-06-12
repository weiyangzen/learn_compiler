# Research: sources/linux/drivers/misc/lkdtm/powerpc.c

## Purpose
This LKDTM category provides a PowerPC-specific test for SLB multihit handling on ppc64 hash MMU systems.

## Important APIs/Data Structures
The file uses PowerPC MMU symbols and inline assembly: `slbmte`, `slbmfee`, `slbmfev`, `mk_vsid_data()`, `mk_esid_data()`, `SLB_NUM_BOLTED`, `mmu_psize_defs`, `mmu_vmalloc_psize`, and `mmu_linear_psize`. The sole registered crashtype is `PPC_SLB_MULTIHIT`.

## Control Flow
`lkdtm_PPC_SLB_MULTIHIT()` checks `radix_enabled()`. On hash MMU it injects duplicate SLB mappings for vmalloc memory, kmalloc memory, and bolted entry 0. Each injected multihit is then provoked by touching the affected address. If the platform handles the exception correctly, execution resumes and the test logs recovery.

## Dependencies
It depends on PowerPC 64S hash MMU support and is only included by LKDTM core when `CONFIG_PPC_64S_HASH_MMU` is enabled. It also depends on slab and vmalloc allocation.

## Integration Points
`powerpc_crashtypes` is conditionally included in LKDTM's category list. The test is triggered through the same LKDTM debugfs/module mechanism as generic categories.

## Risks
Failure to recover from the injected SLB multihit can hang or crash the machine. The test disables preemption around direct SLB writes, so correctness of the assembly sequence is critical.

## Test/Build Signals
On radix MMU, the test logs XFAIL. On hash MMU, expected output includes injection and recovery messages; lack of recovery indicates a serious exception-handling failure.
