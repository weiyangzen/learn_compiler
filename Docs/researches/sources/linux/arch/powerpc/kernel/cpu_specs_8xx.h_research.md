# Research: sources/linux/arch/powerpc/kernel/cpu_specs_8xx.h

## Purpose
Supplies the minimal CPU specification table for 8xx processors, describing their feature set, MMU type, cache sizes, and machine-check handler.

## Important APIs/data structures
- `static struct cpu_spec cpu_specs[] __initdata` with a single `8xx` entry.
- Key fields: `PVR_8xx`, `CPU_FTRS_8XX`, `MMU_FTR_TYPE_8xx`, cache line sizes of 16 bytes, and `machine_check_8xx`.

## Control flow
- `identify_cpu()` matches any PVR with the 8xx mask/value and activates this one specification.
- There is no stepping-specific branching in this file.

## Dependencies
- Depends on 8xx-specific feature macros and `machine_check_8xx`.

## Integration points
- Included via `cpu_specs.h` when `CONFIG_PPC_8xx` is enabled.
- Establishes the baseline architecture contract for 8xx exception and MMU code.

## Risks
- Because there is only one broad entry, any 8xx variant with divergent requirements must be handled elsewhere or this table will under-specify it.
- Cache/MMU values here affect low-level assembly and memory management assumptions.

## Test/build signals
- Build signal is successful 8xx kernel compilation with the expected machine-check handler.
- Runtime signals include correct CPU recognition and stable early boot on 8xx targets.
