# Research: sources/linux/arch/x86/kernel/cpu/sgx/main.c

## Purpose
This file owns EPC-global SGX state: EPC section discovery, free-page accounting, background reclaim/sanitization, NUMA organization, usage-count gating, launch-enclave helper state, memory-failure handling, and overall SGX subsystem initialization.

## Important APIs/data structures
- Global EPC state:
  - `sgx_epc_sections[]`
  - `sgx_epc_address_space`
  - `sgx_active_page_list`
  - `sgx_nr_free_pages`
  - `sgx_numa_nodes`
- Reclaim/sanitize interfaces:
  - `sgx_reclaim_direct()`
  - `sgx_alloc_epc_page()`
  - `sgx_free_epc_page()`
  - `sgx_mark_page_reclaimable()`
  - `sgx_unmark_page_reclaimable()`
- Usage and initialization:
  - `sgx_inc_usage_count()`
  - `sgx_dec_usage_count()`
  - `sgx_update_lepubkeyhash()`
  - `sgx_init()`

## Control flow
At boot, `sgx_init()` checks SGX support, enumerates EPC sections via SGX CPUID leaves, maps them WB, creates per-section page metadata, starts the `ksgxd` reclaimer/sanitizer thread, registers `/dev/sgx_provision`, and attempts both native and KVM SGX device initialization.

The reclaimer thread first sanitizes dirty pages left across kexec with `EREMOVE`, then waits for low-free-page conditions. Reclaim batches pages from the active list, ages them by clearing/tested young bits across all mapped MMs, allocates backing storage, blocks pages with `EBLOCK`, writes them back with `EWB`, handles SECS writeback when needed, and returns EPC pages to the free pool.

The usage-count path ensures `EUPDATESVN` runs only when SGX transitions from unused to used. A dedicated mutex prevents concurrent EPC access during that operation.

## Dependencies
- `encl.c` for backing allocation, page aging, and PTE zapping.
- ENCLS wrappers for `EREMOVE`, `EBLOCK`, `ETRACK`, `EWB`, and `EUPDATESVN`.
- Miscdevice, kthread, NUMA, shmem, xarray, and memory-failure infrastructure.

## Integration points
- Supplies EPC allocation services to all native and virtual SGX paths.
- Exports `sgx_set_attribute()` and KVM-facing launch-key helpers.
- Hooks into generic memory-failure handling for poisoned EPC pages.

## Risks
- EPC reclaim correctness depends on coordinated enclave locks, MM tracking, and multi-stage `EWB` fallback logic.
- Usage-count semantics implicitly assume EPC is empty on first user.
- Kexec sanitization and poisoned-page handling are best-effort and carry unavoidable hardware-state complexity.

## Test/build signals
- Runtime signals include EPC-section discovery logs, working `/dev/sgx_provision`, stable reclaim under EPC pressure, and absence of leak/WARN conditions.
- NUMA sysfs visibility for SGX bytes is another observable signal when enabled.
