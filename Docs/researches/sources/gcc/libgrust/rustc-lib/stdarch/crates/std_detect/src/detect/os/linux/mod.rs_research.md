# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/std_detect/src/detect/os/linux/mod.rs

## Purpose
This file is the Linux OS dispatch layer for runtime feature detection. It selects the architecture-specific probing backend and exposes the expected `check_for` entry point.

## Important APIs/Data Structures
- Private `mod auxvec`.
- Conditional `mod cpuinfo` behind `std_detect_file_io`.
- `cfg_if!` routing for `aarch64`, `arm`, `mips/mips64`, `powerpc/powerpc64`, and a false-returning fallback.

## Control Flow
Compile-time target selection chooses one runtime detector module and publicly re-exports its `check_for`. Unsupported Linux architectures receive a stub implementation that always returns `false`.

## Dependencies
- `cfg_if`.
- Sibling detector modules and shared parsing helpers.
- `crate::detect::Feature` in the fallback branch.

## Integration Points
`detect/mod.rs` loads this file whenever `target_os = "linux"` and `feature = "use_std"`. The selected detector’s `check_for` integrates with the shared cache and public feature-detection macros.

## Risks
- Cargo feature `std_detect_file_io` materially changes which helpers are available.
- Unsupported architectures degrade silently to no runtime detection.

## Test/Build Signals
The module exists only in the runtime-detection path, and the sibling tests plus parser fixture coverage validate the selected backends indirectly.
