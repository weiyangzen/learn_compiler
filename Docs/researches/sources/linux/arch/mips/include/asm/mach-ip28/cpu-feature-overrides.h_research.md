# Research: sources/linux/arch/mips/include/asm/mach-ip28/cpu-feature-overrides.h

## Purpose
Supplies machine-specific CPU capability overrides for the MIPS feature-detection layer. Depending on the platform, it either pins feature macros to known values or intentionally leaves the file empty so generic detection applies.

## Important APIs/Data Structures
Representative macros/constants: `__ASM_MACH_IP28_CPU_FEATURE_OVERRIDES_H`, `cpu_has_watch`, `cpu_has_mips16`, `cpu_has_mips16e2`, `cpu_has_divec`, `cpu_has_vce`, `cpu_has_cache_cdex_p`, `cpu_has_cache_cdex_s`, `cpu_has_prefetch`, `cpu_has_mcheck`, `cpu_has_ejtag`, `cpu_has_llsc`.
Direct dependencies pulled in by the header: `asm/cpu.h`.

## Control Flow
There is no runtime control flow in this header. Its effect is purely at preprocessing time: code compiled after inclusion sees platform-selected `cpu_has_*` style feature constants or, for empty variants, falls back to the generic feature model.

## Dependencies
Depends on the broader MIPS CPU feature framework and on Kconfig selecting this machine header during architecture compilation.

## Integration Points
Integration is through transitive inclusion by generic MIPS headers that materialize per-platform feature policy. Code generation for cache, TLB, ISA extension, and SMP paths depends on the resulting macros.

## Risks
Incorrect overrides can silently miscompile architecture code by enabling unsupported instructions or disabling required workarounds. Empty headers also matter because they document that no local override is intended.

## Test/Build Signals
Primary signal is compile-time behavior across architecture code paths that test CPU feature macros. Platform boot and execution on real hardware validate that the chosen feature model matches the silicon.
