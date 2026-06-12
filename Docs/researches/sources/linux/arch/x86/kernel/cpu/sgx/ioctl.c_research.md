# Research: sources/linux/arch/x86/kernel/cpu/sgx/ioctl.c

## Purpose
This file implements the ioctl state machine for native SGX enclaves: create, add pages, initialize, provision, and SGX2 operations to restrict permissions, modify page types, and remove accepted trimmed pages.

## Important APIs/data structures
- Enclave build and init:
  - `sgx_ioc_enclave_create()`
  - `sgx_ioc_enclave_add_pages()`
  - `sgx_ioc_enclave_init()`
- SGX2 operations:
  - `sgx_ioc_enclave_restrict_permissions()`
  - `sgx_ioc_enclave_modify_types()`
  - `sgx_ioc_enclave_remove_pages()`
- Internal helpers:
  - `sgx_encl_create()`
  - `sgx_encl_add_page()`
  - `sgx_encl_init()`
  - `sgx_enclave_etrack()`
- Dispatcher:
  - `sgx_ioctl()`

## Control flow
Create allocates initial VA support, backing storage, and the SECS EPC page, then executes `ECREATE` and marks the enclave created. Add-pages loops page-by-page, validating `SECINFO`, source mapping executability, EPC availability, and optional measurement via `EEXTEND`. Init validates attribute masks against reserved bits, computes `MRSIGNER` from the provided `SIGSTRUCT`, updates launch-key-hash MSRs, retries `EINIT` across unmasked-event interruptions, and marks the enclave initialized on success.

SGX2 flows all first require initialized SGX2-capable hardware. Restrict-permissions uses `EMODPR` plus `ETRACK`. Modify-types uses `EMODT`, may temporarily zap PTEs when turning regular pages into TCS pages, and updates page metadata. Remove-pages requires previously trimmed-and-accepted pages, zaps mappings, frees EPC residency, erases metadata, and shrinks enclave page accounting.

The top-level `sgx_ioctl()` serializes all ioctl execution with the `SGX_ENCL_IOCTL` bit.

## Dependencies
- `driver.c` for device entry.
- `encl.c` for EPC loading, PTE zapping, and backing/VA helpers.
- `main.c` for launch-key hash updates and global usage count behavior.
- Crypto SHA-256 for MRSIGNER derivation.

## Integration points
- User-space ABI surface for `/dev/sgx_enclave`.
- Uses `sgx_set_attribute()` to grant provisioning permission from `/dev/sgx_provision`.
- Coordinates with the page-fault/reclaim path via page metadata and `ETRACK`/IPI flows.

## Risks
- Build-time and runtime permission models are nuanced: page protections, TCS rules, attribute masks, and SGX2 semantics all interact.
- Many operations intentionally leave partially built state rather than unwinding architectural measurements, so error handling is asymmetric by design.
- The ioctl-serialization bit prevents concurrent ioctl use on one enclave but not races with faults/reclaim, which are handled separately.

## Test/build signals
- Runtime validation is ABI-driven: successful enclave create/add/init and SGX2 transitions are the primary signals.
- Many error paths report partial progress via `count`/`result` fields in the UAPI structures.
