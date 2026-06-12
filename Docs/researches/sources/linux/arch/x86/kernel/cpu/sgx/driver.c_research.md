# Research: sources/linux/arch/x86/kernel/cpu/sgx/driver.c

## Purpose
This file implements the native userspace SGX device `/dev/sgx_enclave`: file open/release, mmap setup, ioctl dispatch wiring, and boot-time device registration after validating SGX launch-control and attribute masks.

## Important APIs/data structures
- Global masks:
  - `sgx_attributes_reserved_mask`
  - `sgx_xfrm_reserved_mask`
  - `sgx_misc_reserved_mask`
- File operations:
  - `sgx_open()`
  - `sgx_release()`
  - `sgx_mmap()`
  - `sgx_get_unmapped_area()`
- Device init:
  - `sgx_drv_init()`
- `sgx_encl_fops` and `sgx_dev_enclave`

## Control flow
Open increments SGX usage count, allocates and initializes a fresh `struct sgx_encl`, and stores it in `file->private_data`. Mmap validates the requested address range and permissions against enclave metadata, registers the current `mm` for notifier tracking, then installs SGX-specific VMA operations and flags. Release drains remaining `mm_list` entries, unregisters MMU notifiers, drops enclave references, and relies on `sgx_encl_release()` for final destruction. Initialization checks SGX launch control and SGX1 support via CPUID, derives reserved masks from CPUID leaves, and registers the miscdevice.

## Dependencies
- `encl.c`/`ioctl.c` for enclave lifetime and ioctl implementation.
- SGX usage-count and CPUID helpers from `main.c`.
- Miscdevice, MMU notifier, VMA, and security-related kernel infrastructure.

## Integration points
- Main user-facing entry point for native enclave management.
- Uses the shared SGX usage counter so EPC-wide operations like `EUPDATESVN` happen only on first use.
- Exposes SGX enclave memory through `mmap()` with SGX VMA ops.

## Risks
- Release-time `mm_list` draining is concurrency-sensitive because processes may have closed the fd but still retain mappings.
- SGX attribute masks are derived from CPUID and must stay consistent with ioctl-side validation.
- Mapping policy rejects some standard mmap patterns (`MAP_PRIVATE`), which is intentional but user-visible.

## Test/build signals
- Runtime signal is successful registration of `/dev/sgx_enclave` and ability to create/mmap enclaves.
- Failure logs explicitly describe why the driver was disabled.
