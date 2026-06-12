# Research: sources/linux/arch/x86/kernel/cpu/zhaoxin.c

## Purpose
This file handles Zhaoxin CPU initialization. It enables vendor crypto/RNG units, marks timing and perf capabilities, initializes Intel-like cache and feature-control state, and registers the vendor descriptor.

## Important APIs/data structures
- `init_zhaoxin_cap()`: reads extended CPUID leaf `0xC0000001`, enables ACE and RNG units via `MSR_ZHAOXIN_FCR57`, and stores vendor feature bits.
- `early_init_zhaoxin()`: marks constant/nonstop TSC based on family and power-management bits.
- `init_zhaoxin()`: full init path combining early init, cacheinfo setup, perfmon probing, feature-control init, and architecture-specific capability bits.
- `struct cpu_dev zhaoxin_cpu_dev`: registration descriptor.

## Control flow
- Early init marks TSC capabilities before more expensive setup.
- Full init invokes Intel cache-info parsing, checks architectural perfmon CPUID leaf 10 for a usable version and counter count, then enables Zhaoxin-specific capability discovery if family >= 6.
- On 64-bit builds it always sets `X86_FEATURE_LFENCE_RDTSC`, then calls `init_ia32_feat_ctl()` to synchronize IA32 feature-control handling with Intel-like paths.
- Vendor registration makes the init hooks available during CPU identification.

## Dependencies
- CPUID/MSR accessors and feature helpers from `asm/cpu.h`, `asm/cpufeature.h`, and `asm/msr.h`.
- Shared CPU init helpers from `cpu.h`, especially Intel cache and feature-control routines.

## Integration points
- Updates `cpuinfo_x86::x86_capability` for both standard and vendor-extended feature words.
- Emits informational logs when hardware crypto or RNG blocks are enabled.
- Integrates with the generic x86 timing, perf, and cache-information paths.

## Risks
- Enabling ACE/RNG units assumes the controlling MSR bits are stable and safe to flip during boot.
- Perfmon exposure is inferred from CPUID leaf 10 heuristics and may miss unusual implementations.
- The file leans on Intel shared helpers, so mismatches between Intel assumptions and Zhaoxin behavior are an ongoing compatibility risk.

## Test/build signals
- Runtime logs confirm ACE or RNG activation.
- Build and behavior vary slightly with `CONFIG_X86_64` and `CONFIG_X86_32` due to capability and cache-size hooks.
