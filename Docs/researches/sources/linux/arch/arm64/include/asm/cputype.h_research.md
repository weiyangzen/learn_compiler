# Research: sources/linux/arch/arm64/include/asm/cputype.h

## Purpose
Defines MPIDR and MIDR decoding helpers, vendor/part identifiers, erratum-target helpers, and CPUID accessors for arm64 CPUs.

## Important APIs/Data Structures
- Structs: `midr_range`, `target_impl_cpu`.
- Functions and entry points: `read_cpuid_id`, `midr_is_cpu_model_range`, `read_cpuid_mpidr`, `read_cpuid_implementor`, `read_cpuid_part_number`, `read_cpuid_cachetype`, `read_cpuid`, `cpu_errata_set_target_impl`, ....
- Important macros/constants: `__ASM_CPUTYPE_H`, `INVALID_HWID`, `MPIDR_UP_BITMASK`, `MPIDR_MT_BITMASK`, `MPIDR_HWID_BITMASK`, `MPIDR_LEVEL_BITS_SHIFT`, `MPIDR_LEVEL_BITS`, `MPIDR_LEVEL_MASK`, `MPIDR_LEVEL_SHIFT`, `MPIDR_AFFINITY_LEVEL`, ....

## Control Flow
The file is a mix of declarative ID tables and small inline extractors. It normalizes affinity levels, implementor/part extraction, MIDR range matching, and register reads used later by errata and capability code.

## Dependencies
- Direct header dependencies: `<asm/sysreg.h>`.
- Supports assembly-specific inclusion paths, so callers must include it from the correct language context.

## Integration Points
Heavily used by cpufeature, hw-breakpoint, cache, and erratum code that needs a stable way to classify CPUs.

## Risks
ID-table mistakes can misclassify CPUs and accidentally enable the wrong workaround or skip a required one.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. It has split C/assembly inclusion paths, so one common failure mode is using it from the wrong compilation context.
