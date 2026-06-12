# Research: sources/linux/arch/powerpc/include/asm/cpu_has_feature.h

## Purpose
Implements the fast runtime predicate used to test PowerPC CPU feature bits.

## Important APIs/data structures
`early_cpu_has_feature()` performs a direct mask check against `cur_cpu_spec->cpu_features` and the `CPU_FTRS_ALWAYS/POSSIBLE` masks. `cpu_has_feature()` either delegates to that helper or, under `CONFIG_JUMP_LABEL_FEATURE_CHECKS`, maps a single feature bit to `cpu_feature_keys[]` static branches.

## Control flow
The normal flow first checks whether a feature is always present, then whether it is even possible in the build, and only then evaluates the runtime state. With jump labels enabled, callers must pass a compile-time single-bit constant; the helper computes `ctzl(feature)` and consults the matching static key.

## Dependencies
Depends on `linux/bug.h`, `asm/cputable.h`, and optionally `linux/jump_label.h`. The debug path also references `static_key_feature_checks_initialized`.

## Integration points
Used pervasively by PowerPC arch code to gate instruction selection, mitigation paths, and hardware-specific fast paths.

## Risks
The jump-label variant assumes compile-time constant, single-bit feature arguments and will deliberately fail builds otherwise. Early use before key initialization falls back, but only if debug instrumentation is enabled to detect it.

## Test/build signals
Build signals include compile-time checking of feature arguments. Runtime confidence comes from correct feature-dependent code selection across different CPU families and jump-label initialization behavior.
