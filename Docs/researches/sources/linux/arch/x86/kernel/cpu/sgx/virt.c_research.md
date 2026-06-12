# Research: sources/linux/arch/x86/kernel/cpu/sgx/virt.c

## Purpose
This file implements the KVM-oriented SGX virtualization backend: the `/dev/sgx_vepc` device for virtual EPC memory and helper entry points that execute `ECREATE`/`EINIT` on behalf of guests.

## Important APIs/data structures
- `struct sgx_vepc`: virtual EPC instance with its own xarray and mutex.
- Device operations:
  - `sgx_vepc_open()`
  - `sgx_vepc_release()`
  - `sgx_vepc_mmap()`
  - `sgx_vepc_ioctl()`
  - `sgx_vepc_init()`
- Guest ENCLS helpers:
  - `sgx_virt_ecreate()`
  - `sgx_virt_einit()`
- Zombie SECS tracking:
  - `zombie_secs_pages`
  - `zombie_secs_pages_lock`

## Control flow
VMA faults on `/dev/sgx_vepc` lazily allocate EPC pages, store them in the virtual-EPC xarray, and insert the PFN into the mapping. Release iterates all pages, speculatively `EREMOVE`s ordinary pages, retries SECS pages after child pages are gone, and keeps still-pinned SECS pages on a global zombie list so later releases can retry cleanup.

The ioctl surface is minimal: `SGX_IOC_VEPC_REMOVE_ALL` attempts `EREMOVE` on all tracked pages and returns the number of SECS pages that still have children elsewhere.

For guest-trapped SGX instructions, `sgx_virt_ecreate()` and `sgx_virt_einit()` validate userspace pointers supplied by KVM, execute the relevant ENCLS instruction with temporary uaccess enabled, and return trap numbers to inject into the guest on faults.

## Dependencies
- Shared EPC alloc/free helpers from `main.c`.
- ENCLS wrappers from `encls.h`.
- Miscdevice, xarray, mmap, and KVM-facing SGX exported symbol infrastructure.

## Integration points
- Optional subsystem enabled by `CONFIG_X86_SGX_KVM`.
- Exports helpers consumed by KVM to emulate/enforce SGX enclave creation and initialization.
- Shares the global SGX usage-count gating with the native driver.

## Risks
- Cross-instance SECS/child relationships create nonlocal cleanup behavior; the zombie SECS list is a deliberate workaround for that.
- The code assumes KVM has already validated many guest-supplied conditions and only does pointer-safety checks locally.
- `EREMOVE` failures due to active enclave execution in the guest are user-induced and intentionally surfaced as busy behavior.

## Test/build signals
- Runtime signals include successful `/dev/sgx_vepc` registration, correct lazy EPC mapping behavior, and working KVM-assisted guest `ECREATE`/`EINIT`.
- Link-time/exported-symbol correctness matters because KVM consumes the guest helper entry points.
