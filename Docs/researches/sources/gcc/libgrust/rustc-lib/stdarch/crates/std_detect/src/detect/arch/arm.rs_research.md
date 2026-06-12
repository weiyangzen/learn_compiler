# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/std_detect/src/detect/arch/arm.rs

## Purpose
This file declares the runtime feature-detection surface for 32-bit ARM targets.

## Important APIs/Data Structures
The file uses `features!` to define `is_arm_feature_detected!`, with runtime-detectable features `neon`, `pmull`, `crc`, and `crypto`. It also marks `v7`, `vfp2`, `vfp3`, and `vfp4` as not runtime detectable.

## Control Flow
As with the other architecture declaration files, runtime behavior is generated elsewhere by the `features!` macro expansion. This file contributes only the declarative feature list and metadata.

## Dependencies
The only direct dependency is the local `features!` macro. Downstream behavior depends on the generic detection and cache layers that the macro wires into.

## Integration Points
This file determines which string literals ARM consumers can pass to `is_arm_feature_detected!` and which ones intentionally fail with compile errors. It is therefore the authoritative feature-name registry for this target within the listed source set.

## Risks
The split between supported and `@NO_RUNTIME_DETECTION` features can surprise users if they assume architecture-version or VFP capabilities are always queryable. Since all stability annotations are unstable, consumer API expectations must track nightly feature-gate policy.

## Test/Build Signals
No local tests are present. The file’s main signal is its minimal declarative shape: correctness here depends on consistent macro expansion and backend mapping rather than algorithmic code in the file itself.
