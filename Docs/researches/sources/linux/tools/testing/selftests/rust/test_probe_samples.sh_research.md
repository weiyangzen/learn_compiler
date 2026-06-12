# Research: sources/linux/tools/testing/selftests/rust/test_probe_samples.sh

## Purpose
Checks that selected Rust sample kernel modules can be loaded and unloaded.

## Important APIs/Data Structures
Uses `rust_sample_modules=(rust_minimal rust_print)` plus KTAP helpers from `../kselftest/ktap_helpers.sh`.

## Control Flow
The script resolves its directory, sources KTAP helpers, verifies each module exists with `/sbin/modprobe -n -q`, skips all if any module is missing, sets a plan matching the module count, then modprobes and removes each module while reporting KTAP pass/fail.

## Dependencies
Depends on bash, `/sbin/modprobe`, kernel modules installed under the running `uname -r`, and the KTAP helper script.

## Integration Points
Integrates Rust sample module loadability with the kselftest rust collection.

## Risks
Requires root or sufficient module-loading privileges. A missing single sample skips the whole test rather than testing the others.

## Test/Build Signals
KTAP pass is one successful load/remove cycle per sample. Missing helper file or module availability yields skip status.
