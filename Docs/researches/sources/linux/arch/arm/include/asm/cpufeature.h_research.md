# Research: sources/linux/arch/arm/include/asm/cpufeature.h

## Purpose
Maps ARM ELF HWCAP/HWCAP2 bits into a unified 64-feature namespace and provides a simple runtime feature test helper.

## Important APIs/data structures
- `MAX_CPU_FEATURES`
- `__hwcap_feature(x)`, `__hwcap2_feature(x)`, `cpu_feature(x)`
- `cpu_have_feature(unsigned int num)`

## Control flow
`cpu_have_feature()` selects between `elf_hwcap` and `elf_hwcap2` based on whether the requested feature index is below or above 32, then checks the corresponding bit.

## Dependencies
Depends on `asm/hwcap.h` and `linux/log2.h`, plus the global `elf_hwcap` and `elf_hwcap2` variables maintained elsewhere.

## Integration points
Used by module autoload matching and CPU-feature-gated code, including the arch crypto modules that register only when the necessary HWCAP bits are present.

## Risks
Feature numbering is split across two bitfields by ABI constraints, so incorrect mapping would break module alias matching and runtime gating. The header intentionally biases the convenience `cpu_feature()` macro toward HWCAP2-covered features.

## Test/build signals
Build signal is correct compilation of feature-match users. Runtime validation appears in module autoloading and feature-gated init paths.
