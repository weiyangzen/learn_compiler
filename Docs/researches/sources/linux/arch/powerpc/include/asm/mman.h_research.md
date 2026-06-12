# Research: sources/linux/arch/powerpc/include/asm/mman.h

## Purpose
Adds PowerPC64-specific VMA protection calculation and validation logic on top of the UAPI `mman.h` constants. It is primarily about support for SAO mappings and optional memory-protection keys.

## Important APIs/Data Structures
Important APIs are `arch_calc_vm_prot_bits(prot, pkey)` and `arch_validate_prot(prot, addr)`. The first maps `PROT_SAO` and, when enabled, pkeys into VMA flags. The second rejects unsupported protection-bit combinations and checks CPU/firmware policy for SAO usage.

## Control Flow
Runtime flow is simple: memory-management code asks for architecture VMA flag bits and then validates requested protections before installing a mapping. The logic only exists on PPC64 non-VDSO builds.

## Dependencies
Dependencies include CPU feature detection, firmware feature checks, memory-management flag definitions, pkey helpers, and config options such as `CONFIG_PPC_MEM_KEYS` and `CONFIG_PPC_PROT_SAO_LPAR`.

## Integration Points
Integration points are mmap/mprotect validation and VMA setup on PowerPC64. Generic MM code delegates these architecture-specific decisions to the helpers here.

## Risks
Risk centers on permissions policy. If SAO is incorrectly accepted under unsupported firmware or CPU conditions, mappings may fail unpredictably later; if validation is too strict, legitimate user-space mappings are rejected.

## Test/Build Signals
Build signals should include PPC64 builds with and without memory keys and with VDSO exclusions respected. Runtime validation should cover SAO mapping requests, pkey propagation, and rejection behavior under LPAR and non-LPAR environments.
