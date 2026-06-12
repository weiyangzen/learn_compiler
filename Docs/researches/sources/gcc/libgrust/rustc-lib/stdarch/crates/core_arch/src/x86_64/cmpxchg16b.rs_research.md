# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86_64/cmpxchg16b.rs

## Purpose
This file exposes a 128-bit compare-and-exchange primitive backed by the `cmpxchg16b` instruction semantics and Rust atomic intrinsics.

## Important APIs/Data Structures
The single public API is `cmpxchg16b(dst, old, new, success, failure) -> u128`. It uses `crate::sync::atomic::Ordering` and dispatches to `crate::intrinsics::atomic_cxchg_*` variants depending on the ordering pair. No local structs are defined.

## Control Flow
The function first `debug_assert!`s 16-byte alignment. It then matches `(success, failure)` against the supported atomic ordering matrix and calls the corresponding intrinsic. Unsupported combinations trigger `crate::core_arch::x86::ud2()`, intentionally aborting with an invalid instruction instead of unwinding. The function returns the previous value from the compare-exchange tuple and discards the success flag.

## Dependencies
This implementation depends on crate-level atomic intrinsics and the x86 `ud2` trap helper. Test-build codegen validation uses `stdarch_test::assert_instr`.

## Integration Points
`x86_64/mod.rs` re-exports the function. It bridges `core_arch` intrinsics with Rust’s atomic-ordering vocabulary, making it an integration point between ISA-specific operations and the crate’s synchronization model.

## Risks
The API is unsafe for several reasons documented in the file: raw-pointer access, mandatory 16-byte alignment, CPU feature requirements, and ordering constraints. The choice to trap with `ud2` for invalid ordering pairs means misuse is catastrophic rather than recoverable. There is no local behavioral test module, so confidence comes mostly from shared atomic infrastructure and instruction-assert metadata.

## Test/Build Signals
The function is guarded by `#[target_feature(enable = "cmpxchg16b")]` and has an `assert_instr(cmpxchg16b, ...)` annotation in test builds. The absence of dedicated runtime tests is a signal that the file relies heavily on correctness of underlying intrinsics and platform support.
