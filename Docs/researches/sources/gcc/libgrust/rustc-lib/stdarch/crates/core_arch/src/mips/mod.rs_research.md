# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/mips/mod.rs

## Purpose
This file is the top-level MIPS module for the subset of `core_arch` covered here. It conditionally exposes the MSA submodule and provides a `BREAK` trap intrinsic wrapper.

## Important APIs/Data Structures
- `#[cfg(target_feature = "fp64")] mod msa;`
- `#[cfg(target_feature = "fp64")] pub use self::msa::*;`
- `pub unsafe fn break_() -> !`

## Control Flow
- Module inclusion is compile-time gated: the `msa` module is only built and re-exported when `target_feature = "fp64"` is active.
- `break_()` is a thin wrapper that never returns and delegates to `crate::intrinsics::abort()`.
- In test builds, `#[cfg_attr(test, assert_instr(break))]` checks that the wrapper lowers to the expected trap instruction.

## Dependencies
- Conditional dependency on the local `msa` module.
- Test-only dependency on `stdarch_test::assert_instr`.
- Runtime dependency on `crate::intrinsics::abort`.

## Integration Points
- This file is the entry point for MIPS architecture intrinsics in the covered subset.
- The `pub use self::msa::*;` re-export means callers only need to know the top-level `mips` module, while the file hides the backend constraint that MSA support is tied to `fp64`.
- `break_()` gives the module at least one always-defined public intrinsic even when MSA is not available.

## Risks
- The file documents an LLVM limitation: building `msa` on non-`fp64` targets fails even if the module is unused. That makes the `cfg` gate a build survival mechanism, not just an optimization.
- `break_()` is mapped through `abort()`, so semantic fidelity depends on the compiler backend preserving the intended trap lowering.
- The public surface is very sparse here; most MIPS functionality is effectively hidden behind the `fp64` gate.

## Test/Build Signals
- The inline comment about LLVM failure is the strongest build signal in the file and explains why the cfg structure exists.
- `assert_instr(break)` shows that correct trap instruction emission matters for validation.
- The lack of local unit tests beyond codegen assertion suggests this module’s confidence comes mostly from compilation/codegen checks rather than rich runtime behavior tests.
