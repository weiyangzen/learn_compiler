# Research: sources/llvm-project/lldb/test/API/lang/rust/enum-structs/main.rs

## Purpose
- Rust fixture defining enum/struct layouts for LLDB value inspection tests.
- Defines enum(s): `DirectTag128`.

## Important APIs and Data Structures
- Enum layout inputs include `DirectTag128`.
- Global values inspected by tests: `CLIKE_DEFAULT_A, CLIKE_DEFAULT_B, CLIKE_U8_A, CLIKE_U8_B, CLIKE_U8_C, CLIKE_U32_A, CLIKE_U32_B, CLIKE_U32_C, ENUM_WITH_TUPLES_A, ENUM_WITH_TUPLES_AA, ENUM_WITH_TUPLES_B, ENUM_WITH_TUPLES_BB, ENUM_WITH_TUPLES_BC, ENUM_WITH_TUPLES_C, ENUM_WITH_TUPLES_CC, ENUM_WITH_TUPLES_D, MIXED_ENUM_A, MIXED_ENUM_B, MIXED_ENUM_C, MIXED_ENUM_D_NONE`.

## Control Flow
- This file primarily declares data layouts consumed by debugger tests.

## Dependencies
- Depends on the Rust compiler's debug info for enum discriminants, tuple variants, struct variants, and niche layouts.

## Integration Points
- Consumed by `TestRustEnumStructs.py`, which finds globals and wraps them in `RustEnumValue` for assertions.

## Risks
- Rust compiler debug-info layout changes can alter synthetic children, discriminant names, or variant field ordering.

## Test and Build Signals
- File has 161 line(s); companion tests inspect 33 global/static value(s).
