# Research: sources/linux/scripts/rustdoc_test_builder.rs

## Purpose
`rustdoc_test_builder.rs` extracts a single rustdoc-generated doctest body from stdin and saves it under `rust/test/doctests/kernel/` using rustdoc's encoded test name.

## Important APIs/Data Structures
The program reads all stdin into `body`, discovers `rustdoc_function_name` by searching for a generated inner function inside `fn main()`, rewrites `Result` return types to `::core::result::Result`, and writes to a path derived from the name after `_rust_kernel_`.

## Control Flow
`main()` reads stdin, finds the generated function signature, applies two string replacements to make `Result` tests use the kernel KUnit assert path instead of panic-style `unwrap()`, computes the output name, and writes the transformed body.

## Dependencies
It depends on Rust standard library I/O and rustdoc's generated function naming and formatting. It assumes doctests are for `rust/kernel` and that the output directory exists.

## Integration Points
This is the first stage of the kernel Rust doctest flow. Its saved files are later consumed by `rustdoc_test_gen.rs`.

## Risks
The extraction is intentionally brittle because rustdoc lacks direct structured output here. Changes in rustdoc formatting, generated function names, or test wrapper shape can make the script panic or miss needed replacements.

## Test/Build Signals
Success writes one transformed doctest file and exits zero. Failure is a Rust panic such as `No test function found in rustdoc's output`.
