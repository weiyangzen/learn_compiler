# Research: sources/linux/arch/sparc/include/asm/mman.h

## Purpose
Extends generic SPARC memory-mapping definitions with architecture-side `mmap` validation and SPARC64 ADI-aware protection/flag handling.

## Important APIs/Data Structures
- `arch_mmap_check` -> `sparc_mmap_check`.
- SPARC64-only helpers `ipi_set_tstate_mcde`, `sparc_calc_vm_prot_bits`, `sparc_validate_prot`, and `arch_validate_flags`.
- Uses `PROT_ADI` and returns `VM_SPARC_ADI` when appropriate.

## Control Flow
Mapping creation first passes through `sparc_mmap_check()`. On SPARC64 with ADI capability, protection-bit calculation can enable ADI, set per-thread `%tstate` flags, and cross-call CPUs running the same mm. Validation helpers reject unsupported protection bits and incompatible VMA flag combinations.

## Dependencies
- Includes UAPI `asm/mman.h`.
- SPARC64 path depends on `asm/adi_64.h`, task register access, and CPU mask helpers.

## Integration Points
The mm subsystem, `mmap`, `mprotect`, and ADI enablement on SPARC64 all depend on these hooks.

## Risks
ADI state spans VMA flags, `mm->context`, thread register state, and per-CPU execution, so partial changes are risky. Incorrect validation could allow unsupported tagged-memory configurations.

## Test/Build Signals
Build signal is mm subsystem compilation with and without `CONFIG_SPARC64`. Runtime signals are successful ordinary mappings plus correct ADI enable/deny behavior.
