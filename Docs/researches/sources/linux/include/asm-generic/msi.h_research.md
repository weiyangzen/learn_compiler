# Research: sources/linux/include/asm-generic/msi.h

## Purpose
Provides generic MSI descriptor and IRQ-domain hooks for architectures without special MSI plumbing.

## Important APIs/Data Structures
- Macros and aliases: `NUM_MSI_ALLOC_SCRATCHPAD_REGS`, `MSI_ALLOC_FLAGS_PROXY_DEVICE`, `MSI_ALLOC_FLAGS_FIXED_MSG_DATA`, `GENERIC_MSI_DOMAIN_OPS`.
- Data declarations: struct `msi_desc`, struct `msi_alloc_info`, struct `msi_desc`, 1 typedef declaration(s).

## Control Flow
There is no runtime dispatch in this header; control flow is selected by preprocessor guards, configuration symbols, and architecture overrides during compilation. Configuration branches visible here include `CONFIG_GENERIC_MSI_IRQ`. Architecture-provided symbols can short-circuit defaults through guards such as `NUM_MSI_ALLOC_SCRATCHPAD_REGS`.

## Dependencies
- Includes: `<linux/types.h>`.
- Configuration symbols: `CONFIG_GENERIC_MSI_IRQ`.

## Integration Points
It is an asm-generic fallback header consumed by architecture headers that either include it directly or override selected symbols before inclusion. Integration is mainly through macro aliases consumed by generic kernel headers. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Build matrices should toggle visible configuration branches such as `CONFIG_GENERIC_MSI_IRQ`.
