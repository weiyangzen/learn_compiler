# Research: sources/linux/tools/testing/selftests/sgx/main.h

## Purpose
This header declares the host-side SGX enclave context, segment metadata, signing key symbols, loader/measurement functions, and enclave entry wrapper.

## Important APIs/data structures
- Defines `ENCL_HEAP_SIZE_DEFAULT`.
- Defines `struct encl_segment` with source pointer, offset, size, mmap protections, SGX flags, and measurement flag.
- Defines `struct encl` with device fd, mapped ELF image, source size, enclave base/size, segment table, `sgx_secs`, and `sgx_sigstruct`.
- Declares `encl_delete`, `encl_load`, `encl_measure`, `encl_build`, `encl_get_entry`, and `sgx_enter_enclave`.

## Control flow
The header has no control flow. It establishes the shared object model used by the SGX loader, signer, and test runner.

## Dependencies
It depends on SGX UAPI types pulled in before or through `defines.h`, standard `off_t`, `size_t`, fixed-width integer types, and the vDSO SGX enclave run structure.

## Integration points
`load.c` owns most `struct encl` population and cleanup, `sigstruct.c` fills `encl.sigstruct`, `main.c` drives tests using the context, and `call.S` implements the declared wrapper.

## Risks
The struct layout is a local cross-file ABI. Any change to fields, ownership semantics, or default heap size must be coordinated with loader cleanup, measurement, and test setup.

## Test/build signals
Successful compilation across all SGX host objects is the primary build signal. Runtime signal is that a fully populated `struct encl` can be loaded, measured, built, entered, and deleted without leaks or stale state.
