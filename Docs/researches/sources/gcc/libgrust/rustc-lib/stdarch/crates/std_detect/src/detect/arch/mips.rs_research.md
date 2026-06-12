# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/std_detect/src/detect/arch/mips.rs

## Purpose
This file declares the runtime feature-detection surface for 32-bit MIPS within `std_detect`.

## Important APIs/Data Structures
It defines `is_mips_feature_detected!` via `features!` and currently exposes one runtime-detectable feature string, `"msa"`, mapped to the `msa` enum/function entry.

## Control Flow
There is no explicit runtime logic here; macro expansion in `detect/macros.rs` generates the actual detection helpers and macro arms.

## Dependencies
The file depends on the `features!` macro and the shared detection backend used by generated predicates. Stability metadata is marked unstable.

## Integration Points
This is the feature-name source for MIPS consumers and for the `simd-test-macro` crate when it selects `is_mips_feature_detected`. Its narrow scope also matches the MIPS-specific forced-test workaround described in the proc-macro crate.

## Risks
Having only one declared feature keeps the file simple but makes expansion correctness easy to overlook. Any mismatch between `"msa"` here and backend detection support would break all MIPS runtime probing.

## Test/Build Signals
There are no local tests. The file’s build signal is mostly structural: successful macro expansion means the MIPS detection namespace remains intact.
