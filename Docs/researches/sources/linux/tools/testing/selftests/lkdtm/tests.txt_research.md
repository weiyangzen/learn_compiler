# Research: sources/linux/tools/testing/selftests/lkdtm/tests.txt

## Purpose
This file is the LKDTM selftest trigger matrix. It lists LKDTM crash/protection tests to run, expected dmesg regexes for success, repeat counts for some tests, and skip rationale for dangerous or non-automatable triggers.

## Important APIs/Data Structures
Each line begins with a trigger name, optionally prefixed by `#` to mark a kselftest skip. Remaining fields are either an expected regex, a `repeat:N` directive followed by an expected regex, or human-readable skip rationale. Examples include BUG/WARNING paths, bounds checks, use-after-free probes, refcount tests, usercopy tests, stackleak, CFI, fortify, and PPC-specific recovery.

## Control Flow
The file has no executable flow, but `Makefile` parses the first field to generate wrapper names and `run.sh` re-reads the matching line to decide whether to skip, how many times to trigger, and which dmesg regex indicates success.

## Dependencies
It depends on the kernel LKDTM module exposing matching trigger names through debugfs. Its regexes depend on kernel log wording for warnings, call traces, sanitizer messages, and mitigation-specific output.

## Integration Points
This is the authoritative data source for LKDTM selftest generation. Any new LKDTM trigger added here automatically becomes a generated test wrapper, with skip/pass behavior handled by `run.sh`.

## Risks
Uncommenting destructive triggers can crash or hang the system during automated runs. Regex drift can cause false failures even when kernel behavior is correct. A trigger present in this file but absent from the running kernel is treated as a skip by `run.sh`.

## Test/Build Signals
Build signal is wrapper generation for every first-field trigger after stripping `#`. Runtime signal is pass, skip, or fail per line based on comment status, trigger availability, and expected dmesg output.
