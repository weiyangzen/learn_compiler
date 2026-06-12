# Research: sources/linux/samples/rust/hostprogs/single.rs

## Purpose
Demonstrate a simple Rust host executable with sibling modules.

## Important APIs/Data Structures
Declares `mod a` and `mod b`; `main` prints a greeting and calls `a::f(b::CONSTANT)`.

## Control Flow
Program startup enters `main`, prints `Hello world!`, then prints the constant through module `a`.

## Dependencies
Depends on host Rust `std` and the sibling files `a.rs` and `b.rs`.

## Integration Points
Built by `samples/rust/hostprogs/Makefile` as the `single` host program.

## Risks
No kernel interaction; risk is limited to build configuration.

## Test/Build Signals
Running the executable should print two lines, including the number `42`.
