# Research: sources/linux/arch/powerpc/include/asm/powernv.h

## Purpose
Provides a minimal public PowerNV platform hook set for nest-MMU setup, CPU hotplug LPCR programming, and transactional-memory initialization.

## Important APIs/data structures
The main declarations are `powernv_set_nmmu_ptcr()`, `pnv_program_cpu_hotplug_lpcr()`, and `pnv_tm_init()`. When `CONFIG_PPC_POWERNV` is disabled, selected hooks collapse to static inline no-ops.

## Control flow
There is no direct executable logic in the header; config guards choose whether callers bind to real PowerNV implementations or to inert stubs. Consumers are expected to call these hooks during early MMU setup, CPU bring-up/hotplug, or architecture initialization.

## Dependencies
This header is almost entirely configuration-driven and relies on the out-of-line PowerNV implementation files for behavior. Its only real dependency is that callers compile with the same `CONFIG_PPC_POWERNV` view.

## Integration points
The file is a narrow bridge from generic PowerPC startup and hotplug code into PowerNV-specific firmware and CPU-state programming. It also signals that nest-MMU support and TM initialization are platform responsibilities on bare-metal POWER systems.

## Risks
The header exposes different symbols depending on configuration, so unguarded call sites can compile only on PowerNV-enabled builds. Because two hooks become stubs while `pnv_program_cpu_hotplug_lpcr()` does not, consumers must already be following config-based call discipline.

## Test/build signals
Build confidence comes from compiling both PowerNV and non-PowerNV kernels without undefined references. Runtime validation requires successful nest-MMU initialization, hotplug LPCR programming, and TM setup on supported bare-metal POWER machines.
