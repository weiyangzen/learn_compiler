# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/std_detect/src/detect/arch/powerpc64.rs

## Purpose
This file declares the runtime-detectable CPU feature names for PowerPC64 targets.

## Important APIs/Data Structures
It uses `features!` to define `is_powerpc64_feature_detected!` with the same three features as the 32-bit PowerPC file: `"altivec"`, `"vsx"`, and `"power8"`.

## Control Flow
There is no explicit logic here. The `features!` macro expansion generates the actual public macro and per-feature predicate functions.

## Dependencies
The file depends on the shared macro generator and backend detection implementation. All surface features carry unstable annotations.

## Integration Points
It is the PowerPC64-specific feature registry consumed by downstream callers and by any macro-generated checks targeting `powerpc64`.

## Risks
The similarity to `powerpc.rs` reduces complexity but creates duplication risk: future changes would need to stay synchronized if the architectures are intended to expose the same detection surface.

## Test/Build Signals
There are no local tests. Compilation and successful macro expansion are the primary validation signals for this file.
