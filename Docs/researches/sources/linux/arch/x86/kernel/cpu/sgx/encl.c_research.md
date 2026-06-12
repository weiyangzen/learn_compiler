# Research: sources/linux/arch/x86/kernel/cpu/sgx/encl.c

## Purpose
This file implements SGX enclave runtime memory management: EPC page load/reload, page-fault handling, reclaim interaction, backing storage lookup/allocation, MM tracking, debug access, VA-slot management, and enclave destruction.

## Important APIs/data structures
- Page load/reload:
  - `sgx_encl_load_page()`
  - `sgx_encl_load_secs()`
  - `__sgx_encl_eldu()`
- Fault/VMA operations:
  - `sgx_vma_fault()`
  - `sgx_vm_ops`
  - `sgx_encl_may_map()`
- Lifecycle:
  - `sgx_encl_release()`
  - `sgx_encl_mm_add()`
  - `sgx_encl_cpumask()`
- EPC/backing helpers:
  - `sgx_encl_alloc_backing()`
  - `sgx_encl_put_backing()`
  - `sgx_zap_enclave_ptes()`
  - `sgx_alloc_va_page()`
  - `sgx_encl_free_epc_page()`

## Control flow
When a mapped enclave page faults, the handler checks whether the page already exists in the metadata xarray. If absent on SGX2, it may dynamically add a page via `EAUG`; otherwise it loads the SECS page if needed, reloads the target page from backing storage via `ELDU`, then inserts a PFN mapping into the VMA.

Reclaim-related reload uses VA slots and PCMD-backed metadata. The file carefully zeroes consumed PCMD entries, opportunistically truncates empty PCMD pages, and coordinates with reclaim state so truncate does not race with pages currently being written out.

MM tracking uses MMU notifiers plus SRCU-protected `mm_list` traversal so functions like `sgx_encl_cpumask()` and `sgx_zap_enclave_ptes()` can find all address spaces that might hold mappings to enclave pages.

Final teardown walks the page xarray, frees or skips reclaim-held EPC pages, tears down VA pages and backing storage, checks for leaks, and drops the global usage count.

## Dependencies
- Low-level ENCLS wrappers from `encls.h`.
- EPC allocation/reclaim helpers from `main.c`.
- MMU notifiers, xarray, shmem backing, and VMA/page-table helpers.
- Shared enclave structures from `encl.h`.

## Integration points
- Installed as the VMA operations backend by `driver.c`.
- Used by `ioctl.c` for page creation, SGX2 type/permission changes, and backing-store interactions.
- Cooperates closely with the EPC reclaimer in `main.c`.

## Risks
- This is the most concurrency-sensitive SGX file: reclaim, page faults, MMU notifier teardown, backing storage, and SRCU/MM locks all intersect.
- The distinction between metadata existence and EPC residency is subtle but critical.
- PCMD truncation logic depends on correctly understanding which pages may soon be reclaimed.

## Test/build signals
- Runtime signals include successful page fault handling, enclave swapping/reload, and stable teardown without EPC leaks or WARNs.
- Build-time coverage is standard but not sufficient to validate locking behavior.
