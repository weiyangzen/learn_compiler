# Research: sources/linux/arch/mips/include/asm/mach-sibyte/cpu-feature-overrides.h

## Purpose
This header declares the architectural feature profile expected for Sibyte MIPS64 processors. It lets generic MIPS code treat Sibyte CPUs as a known capability set rather than performing full dynamic detection for every trait.

## Important APIs/data structures
- Compile-time capability macros including `cpu_has_watch`, `cpu_has_divec`, `cpu_has_prefetch`, `cpu_has_mcheck`, `cpu_has_ejtag`, `cpu_has_llsc`, `cpu_has_vtag_icache`, and `cpu_has_64bits`.
- Revision-family flags: `cpu_has_mips32r1`, `cpu_has_mips64r1`.
- Cache geometry helpers: `cpu_dcache_line_size()`, `cpu_icache_line_size()`, `cpu_scache_line_size()`.
- Platform behavior flags such as `cpu_icache_snoops_remote_store` and `cpu_has_inclusive_pcaches`.

## Control flow
The file only influences compile-time and inline conditionals:
1. Generic code evaluates `cpu_has_*` macros.
2. Cache/TLB/exception logic selects Sibyte-compatible paths.
3. Call sites may inline the cache line size helpers into buffer alignment logic.

## Dependencies
- Depends on the generic MIPS feature-macro ecosystem.
- No local type dependencies beyond standard preprocessor usage.

## Integration points
- Used by cache management, SMP, debugging, and exception subsystems.
- The line-size helpers affect DMA alignment, cache flush ranges, and allocator decisions on Sibyte targets.

## Risks
- Hard-coded cache line sizes assume homogeneous Sibyte implementations.
- If a nonconforming CPU is built under this machine profile, bugs will manifest in subtle cache and interrupt behavior rather than at build time.

## Test/build signals
- Build signal is successful compilation of generic MIPS code that relies on these capabilities and helper macros.
- Runtime signal is correct cache behavior, interrupt vectoring, and debug support on Sibyte systems.
