# Research: sources/linux/arch/x86/kernel/cpu/sgx/driver.h

## Purpose
This header declares the cross-file interface for the SGX driver layer, including global attribute masks, ioctl entry points, and the provisioning file operations object.

## Important APIs/data structures
- Tuning constants for `EINIT` retry behavior:
  - `SGX_EINIT_SPIN_COUNT`
  - `SGX_EINIT_SLEEP_COUNT`
  - `SGX_EINIT_SLEEP_TIME`
- Extern declarations:
  - `sgx_attributes_reserved_mask`
  - `sgx_xfrm_reserved_mask`
  - `sgx_misc_reserved_mask`
  - `sgx_provision_fops`
- Functions:
  - `sgx_ioctl()`
  - `sgx_drv_init()`

## Control flow
No runtime flow in the header itself. It centralizes declarations used by `driver.c`, `ioctl.c`, and other SGX implementation files.

## Dependencies
- SGX UAPI types, MMU notifier and kref infrastructure, shared SGX core header.

## Integration points
- `ioctl.c` consumes retry constants and mask declarations.
- `main.c` exports the provision file operations object referenced here.

## Risks
- The retry constants directly affect latency and behavior of `EINIT`; changing them has behavioral impact beyond a simple declaration edit.
- Header drift would break coordination between device setup and ioctl validation.

## Test/build signals
- Compile-time integration is the main signal.
- Runtime behavior tied to these declarations shows up during enclave initialization and provisioning flows.
