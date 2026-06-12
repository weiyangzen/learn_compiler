# Research: sources/linux/arch/sparc/kernel/pci_sun4v_asm.S

## Purpose
Implements the assembly trap stubs for sun4v PCI hypervisor calls. Each entry marshals arguments into the fast-trap calling convention, executes `ta HV_FAST_TRAP`, and post-processes return values for the C wrappers declared in `pci_sun4v.h`.

## Important APIs/data structures
- Entry points mirror `pci_sun4v.h`, including:
  - IOMMU map/demap/getmap
  - config get/put
  - MSI queue configuration/state/head/tail access
  - MSI/message valid/state/routing access
  - IOTSB configure/bind/map/demap
- Uses SPARC `ENTRY()`/`ENDPROC()` linkage macros and hypervisor opcodes from `asm/hypervisor.h`.

## Control flow
- Each wrapper is straight-line assembly:
  - preserve temporary registers as needed,
  - load the hypervisor opcode into `%o5`,
  - execute `ta HV_FAST_TRAP`,
  - translate hypervisor return registers into the C API’s expected return value and out-parameters.
- Some wrappers normalize error behavior:
  - `pci_sun4v_iommu_map()` returns negative status on failure, mapped-page count on success.
  - `pci_sun4v_config_get()` returns all-ones data on error.
  - getters store secondary values from `%o1`/`%o2` into caller-provided pointers.

## Dependencies
- SPARC assembly/linkage support.
- Hypervisor opcode constants in `asm/hypervisor.h`.
- C declarations in `pci_sun4v.h` must match these calling conventions exactly.

## Integration points
- Called from `pci_common.c` and `pci_sun4v.c` through the C prototypes.
- Forms the only path from the Linux sun4v PCI code into the platform hypervisor.

## Risks
- Minimal validation is done here; most wrappers pass through raw hypervisor status and data.
- Return-value shaping differs per wrapper, so caller misunderstandings would be subtle.
- Assembly/C prototype mismatch would compile but fail badly at runtime.

## Test/build signals
- Link success is the basic build signal.
- Functional runtime validation occurs indirectly when sun4v PCI probe, config access, DMA mapping, and MSI operations succeed.
