# Research: sources/gcc/libgrust/rustc-lib/stdarch/ci/runtest-android.rs

## Purpose
Implements a small test runner that pushes a built Android test binary to a connected device via `adb`, executes it, prints captured output, and validates that all discovered test-result lines report success.

## Important APIs/data structures
- `std::env::args_os`
- `std::process::Command` for `adb wait-for-device`, `adb push`, and `adb shell`
- `Path`/`PathBuf` for destination path construction under `/data/local/tmp`
- Output parsing using `String::from_utf8_lossy` and `lines().filter(...)`

## Control flow
`main` strips `--quiet` from the argument list, asserts exactly one test binary path remains, derives the remote destination, waits for a device, pushes the binary, runs it under `adb shell`, prints status/stdout/stderr, then scans stdout for `test result` lines and panics unless every such line contains both `test result: ok` and `0 failed`.

## Dependencies
- Requires the Android Debug Bridge (`adb`) and a reachable Android device or emulator.
- Depends on the executed test binary printing standard Rust test-harness output.

## Integration points
- Bridges Rust’s normal test output into Android device execution for CI.
- Likely invoked as a custom runner for Android targets from the broader `stdarch` test infrastructure.

## Risks
- The script asserts on argument shape and standard test-output formatting, making it brittle to harness changes.
- There is a minor code smell: after `adb shell`, it asserts `status.success()` from the earlier `push` command rather than `output.status.success()`.
- Device flakiness or ADB connectivity issues can fail the run independent of test correctness.

## Test/build signals
- Successful completion is a strong runtime signal for Android-target tests.
- Printed stdout/stderr aids debugging when on-device tests fail.
