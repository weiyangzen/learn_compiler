# Research: sources/linux/arch/x86/kernel/cpu/match.c

## Purpose
This file implements boot-CPU matching against `struct x86_cpu_id` tables. It is the common helper used by x86 subsystems to select model-specific quirks, policies, or minimum microcode requirements.

## Important APIs/data structures
- `x86_match_cpu(const struct x86_cpu_id *match)`: scans a terminated match table and returns the first matching entry.
- `x86_match_min_microcode_rev(const struct x86_cpu_id *table)`: combines model matching with a `driver_data` microcode floor check.
- `x86_match_vendor_cpu_type()`: helper for vendor-specific hybrid/per-core type matching.
- `struct x86_cpu_id`: carries vendor/family/model/stepping/platform/feature/type filters and `driver_data`.

## Control flow
`x86_match_cpu()` always matches against `boot_cpu_data`. It iterates entries marked valid with `X86_CPU_ID_FLAG_ENTRY_VALID`, then checks vendor, family, model, stepping bitmask, Intel platform ID mask, required feature bit, and vendor-specific CPU type. `x86_match_vendor_cpu_type()` treats `X86_CPU_TYPE_ANY` as wildcard, treats hybrid CPUs as matching all types, and otherwise compares requested type against the vendor-specific topology type field (`topo.intel_type` or `topo.amd_type`).

`x86_match_min_microcode_rev()` calls `x86_match_cpu()` and then compares the matched entry’s `driver_data` field against `boot_cpu_data.microcode`.

## Dependencies
- `boot_cpu_data` and CPU capability helpers.
- `asm/cpu_device_id.h` definitions and feature/type constants.
- Topology fields populated earlier during CPU discovery.

## Integration points
- Used widely by CPU vendor files, drivers, and feature policy code to bind quirks to exact model sets.
- The microcode helper is a convenience API for security/erratum gating based on minimum firmware revision.

## Risks
- Matching only the boot CPU assumes package-wide homogeneity; unusual mixed-CPU systems would violate that assumption.
- Hybrid CPU handling intentionally broadens matches by treating hybrid parts as matching all specific types, which can simplify policy but also hide type-specific distinctions if callers expect strict matching.
- Tables depend on correct termination and valid-flag population.

## Test/build signals
- Build signals: exports both helper symbols for loadable or built-in users.
- Runtime signals: no direct logging; behavior is inferred from the presence or absence of model-specific quirks in consumers such as Intel EPB or SIMD policy code.
