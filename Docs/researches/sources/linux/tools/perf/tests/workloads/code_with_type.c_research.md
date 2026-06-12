# Research: sources/linux/tools/perf/tests/workloads/code_with_type.c

## Purpose
This C workload drives a Rust function so perf data type profiling can observe code and data types emitted by Rust while C handles process naming and signal-based runtime control.

## Important APIs/data structures
The file declares `extern void test_rs(uint count)`, uses a volatile `sig_atomic_t done`, and installs a shared signal handler for `SIGINT` and `SIGALRM`. The entry point is `code_with_type()`, registered by `DEFINE_WORKLOAD(code_with_type)`.

## Control flow
The workload sets the current thread name to `perf-code-with-type`, parses an optional duration and loop count, installs signal handlers, arms `alarm(sec)`, then repeatedly calls `test_rs(num_loops)` until `done` is set. Signal handling is intentionally kept in C because the Rust standard library does not provide the desired minimal signal setup without extra crates.

## Dependencies
It depends on pthread naming, POSIX signals, `alarm()`, `atoi()`, perf workload registration, and the Rust object that exports `test_rs` with C ABI linkage.

## Integration points
The C object integrates with `code_with_type.rs` at link time. Perf tests use the thread name, Rust symbol, and Rust debug/type metadata as sampling targets.

## Risks
If the Rust object is not built or linked, `test_rs` remains unresolved. Signal delivery controls termination, so blocked or ignored `SIGALRM` would make the loop run indefinitely. `uint` must match the Rust `u32` ABI expectation on supported builds.

## Test/build signals
Build success requires mixed C/Rust workload support. Runtime success is normal process exit after the requested duration, defaulting to one second and 100 Rust loop iterations per call.
