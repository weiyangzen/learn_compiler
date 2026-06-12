# Research: sources/linux/arch/x86/kernel/cpu/vortex.c

## Purpose
This file provides the x86 vendor-registration stub for DM&P Vortex86 SoCs and maps a few family/model combinations to human-readable product names.

## Important APIs/data structures
- `struct cpu_dev vortex_cpu_dev`: vendor descriptor with CPUID signature, legacy family/model name tables, and vendor enum.

## Control flow
- There is no custom early or late initialization.
- The descriptor is registered through `cpu_dev_register()`.
- Generic CPU identification uses the descriptor to attach names such as `Vortex86DX`, `Vortex86MX`, or `Vortex86EX`.

## Dependencies
- Generic CPU-vendor registration in `cpu.h`.
- Processor definitions from `asm/processor.h`.

## Integration points
- Purely participates in vendor matching and model-name presentation.
- Leaves all actual feature probing and quirks to generic x86 code.

## Risks
- The file intentionally does not distinguish `Vortex86EX2` from `Vortex86EX` unless higher-level CPUID product-name support does so elsewhere.
- No vendor-specific mitigation or feature handling exists here.

## Test/build signals
- Runtime confirmation is limited to correct model naming on Vortex systems.
- No complex build or runtime branching exists beyond the generic x86 vendor table.
