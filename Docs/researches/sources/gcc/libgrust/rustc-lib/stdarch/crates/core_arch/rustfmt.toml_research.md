# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/rustfmt.toml

## Purpose
Configures rustfmt to ignore the generated SIMD source file during formatting.

## Important APIs/data structures
- `ignore = ["src/simd.rs"]`

## Control flow
No runtime flow. Rustfmt reads this static configuration when formatting the crate.

## Dependencies
- Depends on rustfmt supporting per-crate configuration and ignore lists.

## Integration points
- Protects generated or special-case source from automated formatting changes.
- Complements CI style checks that run `cargo fmt --check`.

## Risks
- If generated-file paths move, this ignore can become stale.
- Ignored files may drift stylistically or structurally without formatter enforcement.

## Test/build signals
- Indirect signal through style checks: rustfmt will skip the ignored file instead of flagging it.
