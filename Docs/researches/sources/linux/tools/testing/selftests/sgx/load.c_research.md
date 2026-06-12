# Research: sources/linux/tools/testing/selftests/sgx/load.c

## Purpose
This file loads the test enclave ELF, maps and describes its segments, creates the SGX enclave through `/dev/sgx_enclave`, adds pages, initializes the enclave, and cleans up resources.

## Important APIs/data structures
- Uses `struct encl` and `struct encl_segment` from `main.h`.
- Public functions are `encl_delete`, `encl_load`, `encl_build`, and `encl_get_entry`.
- Internal helpers include `encl_map_bin`, `encl_ioc_create`, `encl_ioc_add_pages`, and `encl_map_area`.
- Uses SGX ioctls `SGX_IOC_ENCLAVE_CREATE`, `SGX_IOC_ENCLAVE_ADD_PAGES`, and `SGX_IOC_ENCLAVE_INIT`.

## Control flow
`encl_load` opens `/dev/sgx_enclave`, probes that it can be mapped with read and execute permissions, maps `test_encl.elf`, parses ELF program headers, creates segment descriptors, adds an anonymous heap segment, and computes the power-of-two enclave size. `encl_build` reserves an aligned address range, issues enclave create, adds all pages with SECINFO flags, and initializes with the measured sigstruct. `encl_delete` reverses mappings, closes the fd, frees segment tables, and clears the context.

## Dependencies
The loader depends on ELF64 layout, SGX device node behavior, SGX UAPI ioctls, mmap/mprotect semantics, and the local enclave image layout where the first RW segment is the TCS segment.

## Integration points
`main.c` calls `encl_load`, `encl_measure`, and `encl_build` during fixture setup. `sigstruct.c` consumes the populated segment table for measurement. `encl_get_entry` is used by dynamic TCS creation to locate `encl_dyn_entry` in the enclave symbol table.

## Risks
- `/dev` mounted with `noexec` prevents executable SGX mappings and triggers the explicit diagnostic.
- ELF layout assumptions are tight: invalid segment flags or a non-RW first load segment abort setup.
- Resource cleanup must handle partially initialized enclaves without leaking mappings or fds.
- The SGX driver may reject page creation or initialization depending on hardware and kernel support.

## Test/build signals
Build signal is successful compilation into `load.o`. Runtime signals include successful creation of `/dev/sgx_enclave` mappings, no SGX ioctl errors, and later enclave calls reaching `EEXIT`.
