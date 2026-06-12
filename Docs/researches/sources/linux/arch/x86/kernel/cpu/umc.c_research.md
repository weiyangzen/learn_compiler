# Research: sources/linux/arch/x86/kernel/cpu/umc.c

## Purpose
This file is the minimal vendor-registration stub for UMC x86 CPUs. It exists so the x86 CPU identification layer can label legacy UMC processors correctly.

## Important APIs/data structures
- `struct cpu_dev umc_cpu_dev`: vendor descriptor with the UMC vendor string, CPUID signature, legacy family/model name table, and vendor enum.

## Control flow
- There is no active init routine.
- During CPU-vendor registration the descriptor is added with `cpu_dev_register()`.
- When matching a UMC CPU, higher-level generic identification code can use the legacy model-name table to present `U5D` or `U5S`.

## Dependencies
- Generic x86 CPU vendor framework from `cpu.h`.
- Basic processor declarations from `asm/processor.h`.

## Integration points
- Consumed by the architecture CPU identification path, not called directly elsewhere.
- Supplies vendor naming for `/proc/cpuinfo` style reporting and generic CPU setup.

## Risks
- No active feature or quirk handling means any undocumented UMC-specific behavior must be covered elsewhere or remain unsupported.
- Coverage is limited to a tiny set of legacy model IDs.

## Test/build signals
- Runtime signal is correct vendor/model string identification on supported UMC hardware.
- Build inclusion is straightforward because the file has no configuration-specific behavior beyond generic x86 CPU support.
