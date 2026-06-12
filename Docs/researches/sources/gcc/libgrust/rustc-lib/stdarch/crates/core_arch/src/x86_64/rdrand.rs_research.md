# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86_64/rdrand.rs

## Purpose
This file exposes hardware random-number instructions `RDRAND` and `RDSEED` for `x86_64`.

## Important APIs/Data Structures
The public APIs are `_rdrand64_step(val: &mut u64) -> i32` and `_rdseed64_step(val: &mut u64) -> i32`. The linked externs `x86_rdrand64_step` and `x86_rdseed64_step` return `(u64, i32)` pairs containing the generated value and the success flag.

## Control Flow
Each wrapper calls its LLVM intrinsic, destructures the tuple into `(v, flag)`, writes `v` to the caller-provided mutable reference, and returns the flag. There is no retry loop in this file; policy for handling a zero flag is delegated to callers.

## Dependencies
Implementation depends on the LLVM intrinsics `llvm.x86.rdrand.64` and `llvm.x86.rdseed.64`. Test-build dependencies are only `stdarch_test::assert_instr`; there is no local runtime test module.

## Integration Points
`x86_64/mod.rs` re-exports the module. These functions pair naturally with runtime feature-detection macros from `std_detect`, but that coordination is external to the file.

## Risks
The absence of retries is intentional but easy for consumers to misuse if they assume success is guaranteed. Because these are target-feature-gated unsafe intrinsics, unsupported CPUs remain a correctness hazard. Lack of runtime tests in this file means only ABI/codegen shape is checked locally.

## Test/Build Signals
Both wrappers have `#[target_feature]` gates and `assert_instr` annotations for `rdrand` and `rdseed`. The missing semantic test module is a notable signal: build coverage here is lighter than in many neighboring intrinsic files.
