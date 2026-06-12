# Research: sources/linux/scripts/rust_is_available_test.py

## Purpose
`rust_is_available_test.py` is a unittest suite for `scripts/rust_is_available.sh`. It exercises expected success, warning, malformed-output, and failure paths without requiring every scenario to exist on the host.

## Important APIs/Data Structures
The central class is `TestRustIsAvailable`. Its nested `Expected` enum encodes `SUCCESS`, `SUCCESS_WITH_WARNINGS`, `SUCCESS_WITH_EXTRA_OUTPUT`, and `FAILURE`. Helper methods generate temporary executable stand-ins for `rustc`, `bindgen`, and Clang. `run_script()` sets the tested environment, invokes the shell script, validates stdout/stderr conventions, and returns decoded results.

## Control Flow
`setUpClass()` creates temp tools and reads canonical minimum versions from `scripts/min-tool-version.sh`. Each test overrides one or more environment variables, calls `run_script()`, and asserts specific diagnostic substrings. The suite ends with real-program smoke tests for `gcc` and `clang`.

## Dependencies
It depends on Python 3, `unittest`, `tempfile`, `subprocess`, executable permissions, `scripts/min-tool-version.sh`, `rustc --print sysroot`, and optionally real `rustc`, `bindgen`, `gcc`, and `clang` in `PATH`.

## Integration Points
This is the regression test companion for Rust toolchain availability. It encodes output contracts that users and Kbuild diagnostics rely on.

## Risks
The real-program test can fail on hosts without complete Rust kernel tooling. Generated fake tools rely on simple argument substring checks, so they model script behavior rather than full compiler behavior.

## Test/Build Signals
Passing tests show that `rust_is_available.sh` remains silent on stdout, returns expected status codes, prints quick-start references on failures/warnings, accepts supported version suffixes, and detects missing Rust core sources.
