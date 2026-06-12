# Research: sources/gcc/libgrust/rustc-lib/core/src/time.rs

## Purpose
This file implements `core::time::Duration`, the standard unsigned span-of-time type used for timeouts, deadlines, rate calculations, and temporal arithmetic throughout the Rust standard library ecosystem.

## Important APIs/Data Structures
- `struct Duration { secs: u64, nanos: u32 }` stores normalized seconds plus subsecond nanoseconds with invariant `0 <= nanos < 1_000_000_000`.
- Constructors/constants include `new`, `from_secs`, `from_millis`, `from_micros`, `from_nanos`, float constructors, and unstable constants such as `SECOND`, `ZERO`, and `MAX`.
- Accessors include `is_zero`, `as_secs`, `subsec_millis`, `subsec_micros`, `subsec_nanos`, `as_millis`, `as_micros`, `as_nanos`, `as_secs_f64`, and `as_secs_f32`.
- Checked/saturating arithmetic APIs cover `checked_add/sub/mul/div` and unstable `saturating_add/sub/mul`.
- Float scaling/division APIs include `mul_f64`, `mul_f32`, `div_f64`, `div_f32`, plus unstable duration-to-duration division helpers.
- Trait integrations: `Add`, `Sub`, `Mul<u32>`, `Div<u32>`, assignment variants, `Sum`, `Default`, ordering/hash traits, and a custom `fmt::Debug`.

## Control Flow
- `new` normalizes nanoseconds into seconds and panics on carry overflow.
- Checked arithmetic methods perform explicit overflow/underflow handling with `checked_*` primitives and only construct a `Duration` after restoring the normalization invariant.
- Saturating variants delegate to checked variants and substitute `Duration::MAX` or `Duration::ZERO` on failure.
- Float constructors convert through total nanoseconds, explicitly rejecting non-finite, negative, and overflowed inputs via panics.
- Trait impls are thin wrappers over checked operations that `expect(...)` on invalid arithmetic, making operator syntax panic-on-overflow rather than wrap.
- `Sum` uses the `sum_durations!` macro to batch seconds/nanoseconds accumulation while periodically carrying nanos into seconds.
- `fmt::Debug` contains custom decimal formatting logic, precision-aware rounding, and unit selection among `s`, `ms`, `µs`, and `ns`.

## Dependencies
- Uses `crate::fmt` for formatting.
- Uses `crate::iter::Sum` for iterator accumulation integration.
- Uses arithmetic traits from `crate::ops`.
- Uses `crate::cmp::min` and `crate::str::from_utf8_unchecked` inside the debug formatter implementation.

## Integration Points
- This is the canonical duration representation consumed by higher-level timing APIs in `std::time`, thread sleeping, synchronization timeouts, and many library interfaces.
- Float conversion helpers and arithmetic traits make it integrate naturally with numeric code and formatting/logging.
- Because this is in `core`, it is available in `no_std` contexts and underpins broader ecosystem contracts even when OS time facilities are absent.

## Risks
- Operator traits panic on overflow or divide-by-zero; callers expecting infallible arithmetic need the checked/saturating APIs instead.
- Float conversions intentionally truncate after scaling to nanoseconds and can produce rounding differences, especially with `f32`.
- The type cannot represent negative durations; subtraction underflow is an error path rather than a signed result.
- Custom debug formatting includes manual rounding logic, so regressions there would affect diagnostics and snapshot-style tests.

## Test/Build Signals
- The file is heavily documented with examples covering constructors, arithmetic, and formatting expectations.
- A dense set of stability/feature gates marks mature APIs versus still-evolving ones such as duration constants, saturating ops, and duration division.
- Build/test coverage should exercise normalization boundaries, overflow cases, float conversion panics, and debug-format precision behavior because those are the most logic-heavy paths.
