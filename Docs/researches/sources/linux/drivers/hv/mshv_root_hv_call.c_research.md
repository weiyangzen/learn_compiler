# Research: sources/linux/drivers/hv/mshv_root_hv_call.c

## Purpose
This file implements Hyper-V hypercall wrappers used by `mshv_root`. It covers partition lifecycle, memory deposits/withdrawals, GPA/MMIO mapping, VP state pages, VP state transfer, ports/doorbells, stats pages, virtual interrupts, GPA access-state reads, and SPA host-access modification.

## Important APIs/Data Structures
- Partition helpers: `hv_call_create_partition()`, `hv_call_initialize_partition()`, `hv_call_finalize_partition()`, `hv_call_delete_partition()`, `hv_call_withdraw_memory()`.
- GPA helpers: `hv_call_map_gpa_pages()`, `hv_call_map_mmio_pages()`, `hv_call_unmap_gpa_pages()`, `hv_call_get_gpa_access_states()`.
- VP helpers: `hv_call_delete_vp()`, `hv_call_get_vp_state()`, `hv_call_set_vp_state()`, `hv_map_vp_state_page()`, `hv_unmap_vp_state_page()`.
- Interrupt/port/stats helpers: virtual interrupt assert/clear, create/connect/disconnect/delete port, notify ring empty, map/unmap stats pages.
- Host-access helper: `hv_call_modify_spa_host_access()`.

## Control Flow
Most helpers prepare a Hyper-V input page from per-CPU hypercall buffers under local IRQ disable, issue a direct or rep hypercall, convert status to errno, and retry memory-needing failures by depositing pages. Mapping helpers batch page lists to fit a hypervisor page, support 2 MB large-page flags, and unmap partially completed mappings on error. Stats and VP state page mapping choose between hypervisor-provided PFNs and caller-provided overlay GPFNs when running as L1VH with that capability.

Port helpers create and connect doorbell ports used by ioeventfd. Stats mapping supports newer `HVCALL_MAP_STATS_PAGE2` when overlay GPFNs are available and older `HVCALL_MAP_STATS_PAGE` otherwise, including a parent-stats fallback where unsupported parent area maps return success with NULL.

## Dependencies
The file depends on Linux kernel/mm/export APIs, `asm/mshyperv.h` hypercall primitives, Hyper-V HVDK input/output structures, tracepoints from `mshv_root.h`, and global VMM capabilities in `mshv_root`.

## Integration Points
`mshv_root_main.c` uses partition, VP, GPA, state, stats, interrupt, and access-state helpers. `mshv_regions.c` uses GPA map/unmap and SPA host-access helpers. `mshv_eventfd.c` uses virtual interrupt helpers. `mshv_synic.c` uses port and ring-empty helpers. `mshv_debugfs.c` uses stats mapping.

## Risks
Hypercall ABI packing, rep counts, local IRQ scope, and partial completion handling are critical. Incorrect large-page alignment or page-index shifting can map the wrong host pages. Overlay-GPFN allocations must be freed on unmap/error. Memory-deposit retry loops must avoid leaking deposits or treating real hypercall failures as retryable.

## Test/Build Signals
Tracepoints record major partition and VP state-page calls. Runtime signals include successful partition initialization after deposits, correct GPA map/unmap for RAM/MMIO, stats debugfs mapping, doorbell registration, GPA access bitmap queries, and SNP host-access transitions without errors.
