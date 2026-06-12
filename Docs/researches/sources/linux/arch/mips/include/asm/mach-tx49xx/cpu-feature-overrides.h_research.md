# Research: sources/linux/arch/mips/include/asm/mach-tx49xx/cpu-feature-overrides.h

## Purpose
This header defines the static CPU capability profile for TX49xx machines. It tells generic MIPS code which instruction-set and cache features are unavailable and which baseline features, like LL/SC and 64-bit support, are guaranteed.

## Important APIs/data structures
- Capability macros such as `cpu_has_llsc`, `cpu_has_64bits`, `cpu_has_inclusive_pcaches`.
- Negative feature declarations including `cpu_has_mips16`, `cpu_has_mdmx`, `cpu_has_mips3d`, `cpu_has_smartmips`, `cpu_has_dsp`, `cpu_has_mipsmt`, and `cpu_has_userlocal`.
- Revision markers: all `cpu_has_mips32r1/r2` and `cpu_has_mips64r1/r2` are zero.

## Control flow
This header only affects compile-time branching in generic MIPS code. Feature checks become constants, enabling or disabling code paths for LL/SC, multi-threading, ISA extensions, and cache behavior.

## Dependencies
- Relies on generic MIPS code including the machine-specific override at the correct point.

## Integration points
- Impacts exception, atomic, cache, and optional ISA support across the TX49xx build.
- Works alongside other TX49xx machine headers that define IO mapping and memory-space conventions.

## Risks
- As with other override headers, stale assumptions are the main risk.
- Declaring all newer ISA revision flags false means generic code must not expect r1/r2 semantics even if a future derivative partially supports them.

## Test/build signals
- Build-time confirmation comes from generic architecture code compiling for TX49xx without unsupported feature references.
- Runtime confirmation is mainly absence of illegal instruction or cache-behavior regressions.
