# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/rdrand.rs

## Purpose
This file exposes hardware random-number and seed-generation intrinsics backed by Intel's `rdrand` and `rdseed` instructions.

## Important APIs/Data Structures
- `_rdrand16_step(val: &mut u16) -> i32`
- `_rdrand32_step(val: &mut u32) -> i32`
- `_rdseed16_step(val: &mut u16) -> i32`
- `_rdseed32_step(val: &mut u32) -> i32`
- Each LLVM helper returns a tuple `(value, flag)` where `flag` indicates success.

## Control Flow
- Each wrapper calls the matching LLVM intrinsic.
- The returned random value is written to the caller-provided mutable reference.
- The success flag is returned unchanged.
- There is no retry loop inside the API; retry policy is left to callers.

## Dependencies
- LLVM symbols `llvm.x86.rdrand.*` and `llvm.x86.rdseed.*`.
- `stdarch_test::assert_instr` for codegen checking.
- No runtime test module is present in this file.

## Integration Points
- Re-exported by `x86/mod.rs`.
- The functions encode the Intel intrinsic calling convention directly, including the out-parameter plus integer success return.
- Separate `target_feature` gates are used for `rdrand` and `rdseed`.

## Risks
- The instructions can fail transiently and return `0`; callers must implement retry logic if they require a value.
- Only 16-bit and 32-bit forms are present in this file, so any broader API expectation must be satisfied elsewhere.
- Lack of runtime tests means backend lowering and success-flag semantics are validated only indirectly.

## Test/Build Signals
- Every wrapper has an `assert_instr` annotation for either `rdrand` or `rdseed`.
- There are no behavioral tests in the file, which is a weaker signal than most other modules in this work item.
