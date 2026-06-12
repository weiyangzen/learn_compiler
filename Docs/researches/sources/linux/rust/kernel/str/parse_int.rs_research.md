# Research: sources/linux/rust/kernel/str/parse_int.rs

## Purpose

This file implements integer parsing from kernel `BStr` byte strings. It matches kernel-style numeric prefixes and supports signed and unsigned primitive integer types.

## Important APIs and Data Structures

`ParseInt` is the public sealed trait implemented for `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `isize`, and `usize`. The private `FromStrRadix` trait backs parsing and negative conversion. `strip_radix` recognizes `0x`, `0o`, `0b`, and leading `0` octal prefixes.

## Control Flow

`ParseInt::from_str` first detects a leading `-`. Negative inputs strip radix from the remaining digits, parse into `u64`, then call `from_u64_negated` to handle signed minimum values and reject unsigned or out-of-range negatives. Non-negative inputs strip radix and call the target type's `from_str_radix` after UTF-8 validation.

## Dependencies

The module depends on `BStr`, the kernel prelude `Result` and `EINVAL`, core slice dereferencing, `core::str::from_utf8`, and primitive `from_str_radix`/`TryFrom<u64>` implementations.

## Integration Points

This trait gives kernel parsing code a unified entry point for byte strings gathered from sysfs, module parameters, or other C-style buffers before converting them to typed integers.

## Risks

Only UTF-8 digit strings are accepted because parsing delegates to Rust string parsing. Negative parsing uses `u64`, so types wider than 64 bits are intentionally not supported. Leading zero means octal, matching kernel conventions but potentially surprising to users expecting decimal.

## Test and Build Signals

The file has doctest examples for decimal, hex, octal, binary, signed minimum values, and overflow rejection. Macro-generated implementations provide compile-time coverage for all supported primitive types.
