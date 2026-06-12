# Research: sources/gcc/libgrust/rustc-lib/core/src/num/flt2dec/mod.rs

## Purpose
This module is the public facade for float-to-decimal conversion internals. It documents the formatting problem, re-exports decoding primitives, defines reusable formatting data structures, and assembles digit-generation results from Dragon or Grisu into decimal or exponential output parts.

## Important APIs/Data Structures
- Re-exports: `decode`, `DecodableFloat`, `Decoded`, `FullDecoded`.
- Submodules: `decoder`, `estimator`, `strategy::{dragon, grisu}`.
- Constants/helpers:
  - `MAX_SIG_DIGITS = 17` for shortest-mode buffers.
  - `round_up(&mut [u8]) -> Option<u8>` for decimal carry propagation.
- Output model:
  - `Part<'a>` with variants `Zero(usize)`, `Num(u16)`, `Copy(&'a [u8])`.
  - `Formatted<'a> { sign, parts }` with `len()` and `write()`.
  - `Sign` enum controls negative-zero and explicit-plus behavior.
- Main formatting front-ends:
  - `to_shortest_str`
  - `to_shortest_exp_str`
  - `to_exact_exp_str`
  - `to_exact_fixed_str`

## Control Flow
- Internal helpers `digits_to_dec_str` and `digits_to_exp_str` translate normalized digits `0.<buf> * 10^exp` into structured parts without allocating strings.
- `determine_sign` separates NaN/zero/raw-sign cases from regular sign rendering.
- Each public formatter first calls `decode(v)` and handles `Nan`, `Infinite`, and `Zero` locally.
- Finite values delegate digit generation through caller-supplied closures, usually Grisu with Dragon fallback.
- Exact-mode formatters use `estimate_max_buf_len` to cap scratch-buffer requirements and guard against pathological requests for huge precision.
- Fixed-mode formatting has a special zero-like fallback when the digit-generation limit lands before any printable digit.

## Dependencies
- Uses `decoder` for float decomposition.
- Uses `MaybeUninit` extensively to construct slices of `Part` and scratch digit buffers without initializing unused capacity.
- Depends on strategy modules only via injected closures, keeping rendering separate from digit generation.

## Integration Points
- Called by higher-level float formatting in `core`/`std`.
- `strategy::dragon` and `strategy::grisu` plug into the formatter APIs via `FnMut` closures with shared signatures.
- `Part`/`Formatted` form the contract between numeric formatting and later string assembly layers.

## Risks
- `MaybeUninit::slice_assume_init_*` calls require precise initialization discipline; an off-by-one bug here would be memory-unsound.
- `round_up` can increase digit length, so callers must coordinate exponent updates and buffer headroom correctly.
- Zero, NaN, and exponent-bound formatting semantics are centralized here; behavior changes affect all float printing entry points.
- `estimate_max_buf_len` is intentionally approximate. If it ever underestimates, exact-mode callers could panic or truncate.

## Test/Build Signals
- The module-level documentation explicitly points to `coretests::num::flt2dec` as the validation suite for algorithms and formatting assembly.
- Assertions on part-array sizes and buffer lengths make precondition failures obvious in debug/test builds.
- Hidden unstable exposure (`feature = "flt2dec"`) signals that this is internal infrastructure primarily surfaced for testing.
