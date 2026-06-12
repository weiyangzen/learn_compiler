# Research: sources/linux/drivers/cpuidle/Kconfig.mips

## Purpose
This file contributes the MIPS-specific cpuidle configuration entry for CPS-based platforms.

## Important APIs/Data Structures
- `config MIPS_CPS_CPUIDLE` is the only symbol in the file.
- It selects `ARCH_NEEDS_CPU_IDLE_COUPLED` for some MIPS SMP/coherence modes, `GENERIC_CLOCKEVENTS_BROADCAST` for SMP, and `MIPS_CPS_PM` for the low-power backend.

## Control Flow
- When `MIPS_CPS_CPUIDLE` is enabled, `cpuidle-cps.c` is compiled and gains access to the supporting infrastructure it requires for deeper coupled idle states.

## Dependencies
- Requires `MIPS_CPS` and `SYS_SUPPORTS_MIPS_CPS`.
- Conditional coupled-idle support depends on `MIPS_MT || CPU_MIPSR6`.

## Integration Points
- This symbol is sourced from the top-level cpuidle Kconfig and consumed by `drivers/cpuidle/Makefile`.
- Its `select` statements explain why `cpuidle-cps.c` can depend on coupled-idle support without restating the build logic locally.

## Risks
- Incorrect dependency changes here could produce a buildable but nonfunctional CPS idle stack by omitting required PM or coupled-idle infrastructure.

## Test/Build Signals
- Build signal is inclusion of `cpuidle-cps.o`.
- Runtime validation should confirm the chosen platform can expose more than the fallback coherent wait state when the required PM support is present.
