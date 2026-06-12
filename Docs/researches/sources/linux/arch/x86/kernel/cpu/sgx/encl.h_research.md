# Research: sources/linux/arch/x86/kernel/cpu/sgx/encl.h

## Purpose
This header defines the in-kernel software model for SGX enclaves: enclave pages, VA pages, MM tracking, backing storage helpers, and the public enclave-management functions shared across SGX source files.

## Important APIs/data structures
- Core types:
  - `struct sgx_encl_page`
  - `struct sgx_encl_mm`
  - `struct sgx_encl`
  - `struct sgx_va_page`
  - `struct sgx_backing`
- Flags:
  - `SGX_ENCL_IOCTL`
  - `SGX_ENCL_DEBUG`
  - `SGX_ENCL_CREATED`
  - `SGX_ENCL_INITIALIZED`
- Public helpers/prototypes:
  - `sgx_encl_may_map()`
  - `sgx_encl_mm_add()`
  - `sgx_encl_cpumask()`
  - `sgx_encl_page_alloc()`
  - `sgx_encl_load_page()`
  - backing and VA helpers
- `sgx_encl_find()` inline VMA lookup helper.

## Control flow
The header does not implement behavior, but it defines the object graph used by the SGX runtime: an enclave owns page metadata in an xarray, EPC references, backing storage, VA pages, MM-tracking state, and lifecycle flags guarded by its mutex and refcount.

## Dependencies
- Core kernel locking, MM, SRCU, MMU notifier, and xarray types.
- Shared SGX EPC definitions from `sgx.h`.

## Integration points
- Used by `driver.c`, `encl.c`, and `ioctl.c` to coordinate enclave lifetime, page faults, reclaim, and SGX2 operations.
- `sgx_vm_ops` declared here is installed by the device mmap path.

## Risks
- This is a high-coupling header: layout or semantic changes affect page fault handling, reclaim, notifier teardown, and ioctl flows.
- Bit sharing in `sgx_encl_page.desc` between VA-slot offset and reclaim flag is subtle and must stay coordinated with implementation code.

## Test/build signals
- Compile-time integration is strong due to broad use.
- Runtime issues would typically manifest as bad page-fault behavior, reclaim bugs, or broken SGX2 flows.
