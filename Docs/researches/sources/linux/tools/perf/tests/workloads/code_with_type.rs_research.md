# Research: sources/linux/tools/perf/tests/workloads/code_with_type.rs

## Purpose
This Rust workload supplies a simple type and exported function for perf data type profiling. It gives perf a Rust-defined `Buf` structure and predictable arithmetic over its fields.

## Important APIs/data structures
`struct Buf` contains two `u64` fields and one `String` field. `#[no_mangle] pub extern "C" fn test_rs(count: u32)` exports the function name and C ABI expected by the companion C workload.

## Control flow
`test_rs()` initializes a local `Buf`, then loops from `1` up to but not including `count`. Each iteration increments `data1`, applies an extra increment when `data1 == 123`, and accumulates `data1` into `data3`. `data2` is initialized to a Rust `String` and otherwise left untouched.

## Dependencies
The file depends on the Rust standard library for `String`. It is linked with the C workload that declares and repeatedly calls `test_rs()`.

## Integration points
The exported `test_rs` symbol is the ABI bridge from `code_with_type.c`. The `Buf` structure is intentionally present for perf reports that inspect data type information from Rust debug metadata.

## Risks
Optimizations could remove or alter local structure visibility if debug/type information is not emitted as expected. The Rust ABI boundary depends on `u32` matching the C declaration used by the caller. The workload is not intended to validate Rust logic; it exists to provide profiling artifacts.

## Test/build signals
Build success requires Rust support in the perf workload build. Runtime behavior is CPU-local and deterministic for a given `count`, with no I/O or external state.
