# Research: sources/linux/arch/x86/kernel/cpu/sgx/sgx.h

## Purpose
This header defines EPC-wide SGX data structures and helper interfaces shared across the native and virtualization SGX implementations.

## Important APIs/data structures
- EPC-wide types:
  - `struct sgx_epc_page`
  - `struct sgx_numa_node`
  - `struct sgx_epc_section`
- Global EPC section array:
  - `sgx_epc_sections[SGX_MAX_EPC_SECTIONS]`
- Helpers:
  - `sgx_get_epc_phys_addr()`
  - `sgx_get_epc_virt_addr()`
- Public functions:
  - EPC allocation/free and reclaim helpers
  - `sgx_ipi_cb()`
  - `sgx_vepc_init()` stub/real declaration
  - usage-count and launch-key hash helpers

## Control flow
No direct control flow in the header. It encodes the shared model for EPC page ownership and address translation from abstract `sgx_epc_page` objects back to physical and remapped virtual addresses.

## Dependencies
- Generic kernel list/bitops/types support.
- x86 SGX architectural constants from `<asm/sgx.h>`.

## Integration points
- Used by native SGX page fault/reclaim code and by the KVM vEPC backend.
- Exported helpers are the bridge between per-page metadata and the actual EPC mapping created in `main.c`.

## Risks
- EPC page addressing depends on the section array and page layout staying consistent.
- Shared definitions span both native and virtualized SGX paths, so header drift has a broad blast radius.

## Test/build signals
- Compile-time integration is broad.
- Runtime correctness shows up in every EPC allocation, reclaim, and address-translation path.
