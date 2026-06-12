# Research: sources/gcc/libgrust/rustc-lib/core/tests/manually_drop.rs

## Purpose
This file is a focused smoke test for `core::mem::ManuallyDrop`. It verifies that wrapping a type with a `Drop` impl suppresses destructor execution and that unsizing through `ManuallyDrop<[T]>` works for boxed arrays.

## Important APIs and Data Structures
The central API is `ManuallyDrop::new`. `TypeWithDrop` is a local guard type whose `Drop` impl calls `unreachable!()` so any accidental destruction fails loudly. The test also constructs `Box<ManuallyDrop<[TypeWithDrop]>>` to cover DST unsizing.

## Control Flow
The single `smoke` test wraps one value in `ManuallyDrop`, drops the wrapper, and relies on the absence of a panic to prove the destructor was not called. It then repeats the pattern with an array coerced into a boxed slice inside `ManuallyDrop`.

## Dependencies
Only `core::mem::ManuallyDrop` is imported. The file is otherwise self-contained.

## Integration Points
`lib.rs` includes this file as `mod manually_drop;`. There are no shared helpers or cross-file macros involved.

## Risks
The coverage is intentionally narrow. It proves destructor suppression and one unsizing case, but it does not test manual extraction or misuse scenarios such as double-drop hazards. Still, it is a useful regression signal for the basic wrapper contract.

## Test/Build Signals
The only signal is the `smoke` test passing without hitting `unreachable!()`. Any destructor execution or unsizing regression should surface as a runtime failure.
