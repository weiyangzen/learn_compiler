# Research: sources/gcc/libgrust/rustc-lib/core/tests/num/dec2flt/mod.rs

## Purpose
This file is the top-level regression suite for decimal-string-to-float conversion. It validates ordinary literals, extreme exponents, subnormals, infinity/zero handling, parser rejection cases, and known tricky code paths in the `dec2flt` implementation.

## Important APIs and Data Structures
The central helper is the `test_literal!` macro, which takes a polymorphic float literal, renders it multiple ways, and re-parses each string as both `f32` and `f64`. The module also declares sibling submodules `parse` and `rawfp`, which cover lexical parsing and low-level floating-point reconstruction.

## Control Flow
`test_literal!` generates three trusted string forms: source spelling, debug formatting, and scientific formatting. For each form it checks parsing to both widths and their negated forms. The named tests group interesting categories: normal values, special algorithm paths, very large magnitudes, subnormals, overflow to infinity, underflow to zero, a historical fast-path bug on x87, malformed lexical forms like `"."` and `"+"`, accepted `"NaN"`/`"inf"` spellings, and a massive-exponent stress case that must not panic. `borderline_overflow` is deliberately loose and only asserts non-panicking behavior for a known bug.

## Dependencies
This file depends on the standard `FromStr` implementation for `f32`/`f64`, plus the sibling [`parse.rs`](/home/sansha-2/Github/learn_compiler/sources/gcc/libgrust/rustc-lib/core/tests/num/dec2flt/parse.rs) and [`rawfp.rs`](/home/sansha-2/Github/learn_compiler/sources/gcc/libgrust/rustc-lib/core/tests/num/dec2flt/rawfp.rs) modules.

## Integration Points
It sits under `mod num;` in the crate and acts as the coordination point for the two lower-level dec2flt test files. The root crate feature gate `dec2flt` is required for all three files.

## Risks
The suite is intentionally platform-sensitive around extreme float cases. `miri` and Emscripten skips are present because some paths are too slow or historically unstable there. The parser behavior for borderline overflow is acknowledged as buggy, so this file currently protects against crashes more than exact results in that corner.

## Test/Build Signals
Signals are `#[test]` assertions plus `#[cfg_attr(..., ignore)]` guards for slow or historically problematic targets. Successful compilation also confirms that the unstable `dec2flt` support is available in the test crate.
