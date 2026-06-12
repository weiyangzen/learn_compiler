# Research: sources/linux/arch/x86/kernel/cpu/scattered.c

## Purpose
This file discovers x86 CPU features that are not available in the primary CPUID feature leaves and are instead scattered across multiple CPUID leaves/subleaves.

## Important APIs/data structures
- `struct cpuid_bit`: describes one feature bit location.
- `cpuid_bits[]`: sorted table mapping Linux x86 feature bits to CPUID leaf/register/bit positions.
- `init_scattered_cpuid_features(struct cpuinfo_x86 *c)`: enumerator that sets feature bits.

## Control flow
The initializer walks `cpuid_bits[]` until the sentinel entry. For each entry it first validates that the leaf exists by querying the corresponding max CPUID level, then executes `cpuid_count()` for the required leaf/subleaf, and finally sets the feature in `cpuinfo_x86` if the target register bit is present.

## Dependencies
- CPUID helpers from x86 processor headers.
- `set_cpu_cap()` and `cpuinfo_x86`.
- Feature definitions in the global x86 capability namespace.

## Integration points
- Called during CPU feature detection to augment the baseline capability set.
- Supplies feature bits used by resctrl, SGX, topology, and many other x86 subsystems.

## Risks
- The table must stay sorted and accurate; bad leaf metadata can skip features or probe invalid leaves.
- Some features have vendor-specific duplicate entries, e.g. `X86_FEATURE_MBA`, which requires careful maintenance.

## Test/build signals
- Build-time signal is minimal because the logic is table-driven.
- Runtime validation is indirect through expected feature flags appearing and enabling downstream subsystems.
