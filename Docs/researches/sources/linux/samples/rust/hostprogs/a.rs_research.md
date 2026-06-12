# Research: sources/linux/samples/rust/hostprogs/a.rs

## Purpose
Provide a helper module for the Rust host-program sample.

## Important APIs/Data Structures
Exports `pub(crate) fn f(x: i32)`, which prints a formatted number using `println!`.

## Control Flow
There is no standalone control flow; `single.rs` calls `a::f`.

## Dependencies
Depends only on the Rust standard library available to host programs.

## Integration Points
Imported by `single.rs` via `mod a`.

## Risks
No runtime risks beyond demonstration output.

## Test/Build Signals
Compiles as part of the `single` host program and prints the supplied integer when called.
