# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/std_detect/src/detect/arch/powerpc.rs

## Purpose
This file declares the runtime-detectable CPU feature names for PowerPC targets.

## Important APIs/Data Structures
Through `features!`, it defines `is_powerpc_feature_detected!` with three feature strings: `"altivec"`, `"vsx"`, and `"power8"`.

## Control Flow
The file is declarative only. Control flow for the public macro and generated predicate functions comes from the shared `features!` expansion machinery.

## Dependencies
It depends on the `features!` macro and the detection backend used by the generated `check_for` calls. All declared features are marked unstable.

## Integration Points
This file establishes which feature strings are accepted by PowerPC runtime probes. It also determines the `Feature` enum variants contributed by this architecture declaration.

## Risks
The risk profile is mostly naming and backend consistency. Since the file does not define aliases or unsupported-runtime entries, any future feature additions would have to be coordinated carefully with backend support.

## Test/Build Signals
There are no local tests. The small, explicit feature list is the clearest signal of the currently supported PowerPC runtime-detection surface.
