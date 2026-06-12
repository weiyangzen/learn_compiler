# Research: sources/linux/arch/x86/kernel/cpu/transmeta.c

## Purpose
This file registers Transmeta CPU support and performs vendor-specific early capability discovery, cache sizing, revision reporting, and hidden-capability enablement.

## Important APIs/data structures
- `early_init_transmeta()`: reads Transmeta-private CPUID leaves and stores vendor-specific capability bits.
- `init_transmeta()`: full init path that reports CPU and Code Morphing Software revisions, exposes hidden CPUID flags through an MSR dance, and marks constant-TSC support.
- `struct cpu_dev transmeta_cpu_dev`: registration descriptor for the x86 CPU vendor table.

## Control flow
- Early init checks for Transmeta private CPUID range `0x80860000+` and records leaf `0x80860001` feature bits.
- Full init reruns early detection, populates cache sizes, reports processor revision/frequency and CMS revision from multiple vendor leaves, and reconstructs a 64-byte product string from leaves `0x80860003` through `0x80860006`.
- It temporarily unmasks hidden capabilities via MSR `0x80860004`, refreshes standard CPUID feature word 1 EDX, and restores the original MSR value.
- If `CONFIG_SYSCTL` is enabled it disables address-space randomization because Transmeta translation reportedly suffers badly from randomized VA layouts.

## Dependencies
- Generic CPU init helpers in `cpu.h`.
- CPUID and MSR accessors in `asm/msr.h` and `asm/cpufeature.h`.
- Cache-size probing and scheduler/clock headers for side effects and declarations.

## Integration points
- Registers through `cpu_dev_register()` so vendor matching can select this init path during CPU identification.
- Updates `cpuinfo_x86::x86_capability` and `X86_FEATURE_CONSTANT_TSC`.
- Impacts system-wide `randomize_va_space` on Transmeta systems.

## Risks
- The hidden-capability MSR manipulation assumes the vendor MSR exists and behaves as documented.
- Disabling ASLR is a broad system policy change and can surprise userspace security expectations.
- Support is entirely vendor-specific and largely untestable on modern hardware.

## Test/build signals
- Runtime success is visible through `CPU:` revision and CMS log lines.
- Build inclusion follows the generic x86 CPU vendor registration path; meaningful testing requires rare Transmeta hardware or emulation.
