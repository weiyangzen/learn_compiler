# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/acle/ex.rs

## Purpose
This file implements ACLE exclusive load/store intrinsics and monitor-clearing support for AArch32 synchronization primitives.

## Important APIs/Data Structures
- Public APIs include:
  - `__clrex()`
  - `__ldrexb`, `__ldrexh`, `__ldrex`
  - `__strexb`, `__strexh`, `__strex`
- Each API binds directly to an LLVM intrinsic such as `llvm.arm.ldrex.p0i8` or `llvm.arm.strex.p0i32`.

## Control Flow
- Feature-gated `#[cfg]` blocks control which operations exist on which ARM architecture levels.
- Every function is a thin wrapper:
  - exclusive loads call the backend intrinsic and cast to the requested width
  - exclusive stores call the backend intrinsic and return the success/failure flag
  - `__clrex` invokes `llvm.arm.clrex` where the instruction exists
- There is no higher-level retry loop or lock algorithm in this file; it exposes the raw primitives only.

## Dependencies
- Depends on ARM LLVM intrinsics for exclusive access instructions.
- Uses only core integer casts and compile-time target-feature selection.

## Integration Points
- Re-exported by `acle/mod.rs` as part of the low-level synchronization API.
- Intended to be paired with barriers and register operations by higher-level atomic or runtime code.

## Risks
- Raw pointers make all functions memory-unsafe if the caller provides invalid addresses or violates required aliasing and synchronization rules.
- The architecture matrix is subtle; missing `__clrex` support on some cores is documented in comments but still easy for consumers to misunderstand.
- No semantic tests are present here, so correct mapping to the backend is trusted largely from intrinsic naming and compile-time gating.

## Test/Build Signals
- The file contains detailed support comments for each intrinsic, which are effectively part of the contract.
- Lack of local tests means build confidence depends on LLVM intrinsic stability and downstream usage tests.
