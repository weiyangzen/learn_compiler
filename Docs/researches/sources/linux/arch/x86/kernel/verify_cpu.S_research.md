# Research: sources/linux/arch/x86/kernel/verify_cpu.S

## Purpose
This assembly helper verifies that a CPU can support the kernel’s required x86 feature set, especially long mode and SSE, during very early 32-bit startup contexts.

## Important APIs/data structures
- `verify_cpu`: the single local symbol exported through `SYM_FUNC_START_LOCAL`/`SYM_FUNC_END`.
- `SSE_MASK`: derived from required feature masks and used to validate SSE/SSE2 support.
- MSRs touched: `MSR_IA32_MISC_ENABLE` on Intel and `MSR_K7_HWCR` on AMD.

## Control flow
- The routine first saves and sanitizes flags so dangerous incoming flag state does not affect verification.
- On non-64-bit compilation paths it checks whether `cpuid` exists by toggling the ID flag.
- It validates that basic CPUID leaf 1 exists, identifies AMD vs Intel vendors, and on qualifying Intel CPUs clears the XD-disable bit in `IA32_MISC_ENABLE`.
- It checks required base features in CPUID leaf 1 and required extended features in CPUID leaf `0x80000001`.
- It then verifies SSE support; for AMD, if SSE bits are absent, it tries to enable SSE through `MSR_K7_HWCR` once and re-tests.
- Return convention is simple: `%eax = 0` on success, `%eax = 1` on failure.

## Dependencies
- CPU feature masks from `cpufeatures.h`/`cpufeaturemasks.h` and MSR indices from `msr-index.h`.
- The file relies on being included into multiple early-boot assembly contexts rather than compiled as a normal standalone object with external call sites.

## Integration points
- The header comment identifies inclusion sites in compressed boot code, secondary CPU trampoline code, and 32-bit startup code.
- Side effects on XD disable and AMD SSE enablement affect subsequent early boot execution before higher-level CPU init runs.

## Risks
- This runs extremely early, before normal kernel services exist, so any logic error is a boot blocker.
- The vendor-specific MSR writes assume old CPU-family behavior and guard them with family/model checks; incorrect gating would risk MSR faults or wrong configuration.
- Because the file returns only success/failure, detailed failure diagnosis must happen at the caller level.

## Test/build signals
- Build signal: inclusion in multiple startup assembly files is the main sign this helper is part of boot-critical paths.
- Runtime signal is binary: startup continues or callers detect `%eax == 1` and halt/report unsupported hardware.
