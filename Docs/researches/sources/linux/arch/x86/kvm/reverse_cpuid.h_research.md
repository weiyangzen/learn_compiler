# Research: sources/linux/arch/x86/kvm/reverse_cpuid.h

## Purpose
`reverse_cpuid.h` provides compile-time and inline helpers that map KVM/Linux `X86_FEATURE_*` identifiers back to the CPUID leaf/index/register/bit that advertises the feature. It lets KVM manipulate guest CPUID entries using feature constants while still honoring the hardware CPUID layout.

## Important APIs/data structures
- Macro `KVM_X86_FEATURE()` defines KVM-only feature words aligned to CPUID leaves.
- The file introduces KVM-scoped feature constants for SGX, AVX10, Intel mitigation bits, AMD PERFMON_V2, and similar subleaf features not conveniently represented by the kernel’s existing feature words.
- `struct cpuid_reg` stores `{ function, index, reg }`.
- Static table `reverse_cpuid[]` maps CPUID word numbers to concrete CPUID leaf/subleaf/register triples.
- Key inline helpers: `reverse_cpuid_check()`, `__feature_translate()`, `__feature_leaf()`, `__feature_bit()`, `x86_feature_cpuid()`, `cpuid_entry_get_reg()`, `cpuid_entry_get()`, `cpuid_entry_has()`, `cpuid_entry_clear()`, `cpuid_entry_set()`, and `cpuid_entry_change()`.

## Control flow
- `__feature_translate()` rewrites scattered kernel feature words into KVM-defined feature words that match the actual hardware CPUID leaf layout.
- `__feature_leaf()` and `__feature_bit()` derive the backing CPUID word and bitmask, guarded by `reverse_cpuid_check()` build-time assertions.
- Entry access helpers compute the target register pointer for a `struct kvm_cpuid_entry2` and then read/set/clear/change the relevant bit in place.

## Dependencies
- Uses `uapi/asm/kvm.h` for CPUID entry structures and `asm/cpufeature.h` / `asm/cpufeatures.h` for feature constants and `NR_CPUID_WORDS`.

## Integration points
- Intended for KVM CPUID filtering/building code that wants to express policies in terms of `X86_FEATURE_*` rather than hard-coded leaf/register values.
- Bridges Linux-defined and KVM-defined feature namespaces.

## Risks
- The helpers are only valid for hardware-defined CPUID words; misuse with Linux-only feature words is prevented by `BUILD_BUG_ON` checks.
- Any kernel cpufeatures reshuffling that is not mirrored in `__feature_translate()` can silently break mappings for scattered features.

## Test/build signals
- `reverse_cpuid_check()` is almost entirely compile-time validation, with `BUILD_BUG_ON` enforcing table completeness and banning Linux-only CPUID words.
- Open-coded `cpuid_entry_change()` is tuned for codegen, indicating this header is used in hot-enough paths to justify micro-optimization.
