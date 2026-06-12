# Research: sources/linux/arch/powerpc/platforms/pseries/lpar.c

## Purpose
Provides the core pSeries LPAR runtime support layer. It manages VPA/SLB shadow/dispatch trace log registration, shared-processor dispatch statistics, hash-MMU hypervisor page table operations, HPT resize, CMO page state hints, hypervisor call tracing, memory entitlement queries, and debug/procfs exposure for several of those facilities.

## Important APIs/data structures
- DTL/VPA lifecycle: `alloc_dtl_buffers()`, `register_dtl_buffer()`, `vpa_init()`.
- Dispatch-stat machinery: `struct dtl_worker`, `struct vcpu_dispatch_data`, `dtl_worker_enable()`, `process_dtl_buffer()`.
- Hash MMU hooks: `pSeries_lpar_hpte_insert()`, `pSeries_lpar_hpte_remove()`, `pSeries_lpar_hpte_updatepp()`, `pSeries_lpar_flush_hash_range()`, `pSeries_lpar_hugepage_invalidate()`, `hpte_init_pseries()`.
- HPT resize state: `struct hpt_resize_state`, `pseries_lpar_resize_hpt()`.
- Hypervisor tracing: `hcall_tracepoint_key`, `__trace_hcall_entry()`, `__trace_hcall_exit()`.
- Entitlement queries: `h_get_mpp()`, `h_get_mpp_x()`.
- Debug/procfs interfaces: `vcpudispatch_stats_proc_ops`, `vpa_fops`.

## Control flow
- Early per-CPU setup allocates DTL buffers and registers VPA/SLB shadow/DTL via `vpa_init()`.
- If shared-processor dispatch stats are enabled through `/proc/powerpc/vcpudispatch_stats`, the file:
  - allocates associativity caches;
  - widens `dtl_mask` globally;
  - registers CPU-hotplug callbacks;
  - starts per-CPU delayed workers that consume DTL entries and classify dispatch locality/NUMA distance.
- For hash-MMU kernels, this file supplies the MMU hypervisor operations table:
  - insert/remove/update/find individual HPTEs through `plpar_pte_*`;
  - clear the HPT for kexec, falling back to manual iteration if `H_CLEAR_HPT` fails;
  - invalidate TLB/hash entries in bulk using `H_BULK_REMOVE` or `H_BLOCK_REMOVE` when firmware supports them;
  - parse TLB block invalidate characteristics from system parameters to decide whether block removal can be used;
  - optionally resize the HPT with prepare/commit sequencing and a stop-machine commit phase.
- For radix kernels, `radix_init_pseries()` registers the process table with the hypervisor instead of setting hash ops.
- `arch_free_page()` optionally emits `H_PAGE_INIT` unused-page hints when CMO free hinting is enabled.
- Hypervisor call tracepoints are guarded against recursion with per-CPU depth tracking and optionally a static key.
- Additional initcalls reserve the VRMA context ID and create debugfs/procfs files.

## Dependencies
- Heavy use of PowerPC hypervisor wrappers in `asm/plpar_wrappers.h`.
- CPU/PACA/LPPACA state, SLB and MMU definitions, TLB batching, and debugfs/procfs infrastructure.
- Firmware feature flags such as `FW_FEATURE_SPLPAR`, `FW_FEATURE_BULK_REMOVE`, `FW_FEATURE_BLOCK_REMOVE`, `FW_FEATURE_HPT_RESIZE`, and `FW_FEATURE_CMO`.
- Stop-machine and CPU hotplug APIs for safe global MMU and DTL operations.

## Integration points
- Exports low-level hcall wrappers and `h_get_mpp()` for other pSeries files like `lparcfg.c`.
- Supplies `mmu_hash_ops` and radix process-table registration used by the architecture MMU code.
- Feeds procfs/debugfs interfaces consumed by user tooling such as `lparstat`.
- Participates in kexec through HPT clearing and in tracepoints through hcall entry/exit hooks.

## Risks
- The file mixes several high-privilege subsystems; mistakes here affect scheduling visibility, MMU correctness, or hypervisor contract compliance.
- DTL statistics rely on correct synchronization among CPU hotplug, worker migration checks, and buffer wrap handling.
- HPT resize and bulk remove paths assume firmware semantics precisely; incorrect fallback or return-code handling would corrupt address translation.
- Some failure paths use `BUG()`/`panic()` because recovery is not practical at this layer.
- CMO and tracing features are highly configuration-sensitive and can silently change behavior depending on kernel build and firmware capabilities.

## Test/build signals
- Build behavior changes significantly with `CONFIG_PPC_SPLPAR`, `CONFIG_PPC_64S_HASH_MMU`, `CONFIG_PPC_RADIX_MMU`, `CONFIG_TRACEPOINTS`, `CONFIG_DEBUG_FS`, and `CONFIG_PPC_SMLPAR`.
- Runtime signals include procfs/debugfs creation, DTL registration warnings, HPT resize logs, and printed support for `H_BLOCK_REMOVE`.
- Correct integration is also implied by successful boot under both hash and radix MMU modes and by clean kexec behavior.
