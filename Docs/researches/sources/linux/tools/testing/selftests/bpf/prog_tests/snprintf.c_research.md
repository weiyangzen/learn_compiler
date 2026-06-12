# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/snprintf.c

## Purpose
This test validates `bpf_snprintf()` formatting support, return values, truncation/overflow handling, and verifier rejection of invalid format strings.

## Important APIs/data structures
The file defines expected output/return macros for numeric, IP, symbol, address, string, overflow, padding, no-argument, and no-buffer cases. It uses `test_snprintf` for positive runtime checks and `test_snprintf_single` for load-time validation of a single format string copied into rodata.

## Control flow
`test_snprintf()` runs positive and negative subtests. `test_snprintf_positive()` loads and attaches the main skeleton, sets `pid`, triggers a tracepoint, and compares BSS output buffers and return values. Symbol and hashed pointer checks use prefix/return comparisons where exact output is not stable. `test_snprintf_negative()` repeatedly calls `load_single_snprintf()` with valid and invalid formats and asserts load success or failure.

## Dependencies
Dependencies include generated skeletons, tracepoint attachment, current PID filtering, BPF helper format validation, and kernel symbol formatting behavior.

## Integration points
The positive path integrates BPF runtime formatting with user-space BSS checks. The negative path integrates verifier format-string validation with skeleton rodata mutation before load.

## Risks
Exact formatting expectations are sensitive to kernel helper semantics. Symbol output can vary due to compiler inlining, and pointer hashing varies by boot, so the test intentionally avoids exact checks for those parts. Non-ASCII and non-printable validation depends on verifier policy.

## Test/build signals
Passing requires all expected BSS strings/return lengths on the positive path and the expected load success/failure matrix for format strings such as unterminated strings, too many specifiers, invalid `%p` variants, non-ASCII specifiers, and valid non-ASCII plain text.
