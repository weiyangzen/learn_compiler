# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/rdtsc.rs

## Purpose
This file exposes timestamp-counter intrinsics for reading the processor cycle counter, with and without the auxiliary `IA32_TSC_AUX` value.

## Important APIs/Data Structures
- `_rdtsc() -> u64` reads the timestamp counter.
- `__rdtscp(aux: *mut u32) -> u64` reads the counter and writes the auxiliary value through a pointer.
- LLVM bindings `llvm.x86.rdtsc` and `llvm.x86.rdtscp` provide the implementation.

## Control Flow
- `_rdtsc` is a direct call to the LLVM intrinsic.
- `__rdtscp` casts the caller's `*mut u32` to the byte-pointer shape expected by LLVM and delegates.
- No serialization is inserted by the Rust wrapper itself; the semantic difference between `rdtsc` and `rdtscp` is entirely in the instruction used.

## Dependencies
- `stdarch_test::assert_instr` and `stdarch_test::simd_test`.
- Shared x86 module namespace for exposure.
- LLVM timestamp-counter intrinsics.

## Integration Points
- Re-exported through `x86/mod.rs`.
- Provides low-level timing primitives that other benchmark or runtime code can consume without depending on inline assembly directly.
- The tests are gated with `sse2`, which is not a target-feature requirement of the functions themselves but reflects the broader test harness environment.

## Risks
- `rdtsc` is documented here as non-serializing, so callers can easily misuse it for precise ordering measurements.
- `__rdtscp` writes through a raw pointer; validity is caller-managed.
- Values are hardware-dependent and inherently nondeterministic, so correctness tests can only assert weak properties.

## Test/Build Signals
- `assert_instr(rdtsc)` and `assert_instr(rdtscp)` verify code generation.
- Runtime tests check only that the returned counter is nonzero, which is intentionally weak but practical for this kind of primitive.
