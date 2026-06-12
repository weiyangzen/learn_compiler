# Research: sources/linux/arch/arm/include/asm/arm_pmuv3.h

## Purpose
Defines ARM32 inline accessors, register encodings, and feature/version helpers for the ARMv8 PMUv3 performance monitor unit.

## Important APIs/data structures
- Register aliases for `PMCR`, `PMCCNTR`, `PMCNTENSET/CLR`, `PMOVSR`, `PMSELR`, `PMEV*`, `PMCEID*`, `PMUSERENR`, `PMCCFILTR`.
- Indexed helpers `read_pmevcntrn()`, `write_pmevcntrn()`, `write_pmevtypern()`.
- Control/status helpers `read_pmmir()`, `read_pmuver()`, `write_pmcr()`, `read_pmcr()`, `write_pmccntr()`, `read_pmccntr()`, `write_pmovsclr()`, `read_pmovsclr()`, `write_pmuserenr()`.
- Version helpers `pmuv3_implemented()`, `is_pmuv3p4()`, `is_pmuv3p5()`, `is_pmuv3p9()`, `read_pmceid0()`, `read_pmceid1()`.
- Stubbed KVM/ICNTR helpers for unavailable features on arm32.

## Control flow
The file is mostly direct inline register access. The indexed event-counter helpers dispatch through the `PMEVN_SWITCH` macro, while version helpers interpret `CPUID_EXT_DFR0` and gate wider event-ID reads on PMUv3.1+. Several functions are intentional no-ops or constant-false stubs on arm32, such as instruction counter access and KVM PMU resync helpers.

## Dependencies
Depends on `asm/cp15.h` sysreg macros and `asm/cputype.h` for `read_cpuid_ext()`. It assumes the wider PMUv3 naming model is mapped onto AArch32 CP15 accessors.

## Integration points
Used by perf, PMU, and virtualization code that needs PMUv3 register access from ARM32. It provides the low-level architecture contract for configuring counters and discovering PMU revision support.

## Risks
The mixture of real helpers and arm32 stubs means callers must understand which PMUv3 features are unavailable in AArch32. Indexed access relies on macro expansion correctness; unsupported counter numbers fall through to default zero/no-op behavior in the switch helpers.

## Test/build signals
Build signal is successful inclusion wherever PMUv3 support is compiled. Runtime validation comes from perf counter programming, event-ID discovery, and correct PMU version interpretation.
