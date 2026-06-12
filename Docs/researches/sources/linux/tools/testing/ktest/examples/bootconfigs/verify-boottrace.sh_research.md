# Research: sources/linux/tools/testing/ktest/examples/bootconfigs/verify-boottrace.sh

## Purpose

`verify-boottrace.sh` validates that the boottrace bootconfig example configured ftrace, event filters, hist triggers, instances, snapshots, and trace options as expected.

## Important APIs/Data Structures

Helper functions `compare_file()`, `compare_file_partial()`, `file_contains()`, and, where needed, `compare_mask()` assert tracefs or procfs file contents. The script checks event filters/enables, synthetic-event triggers, instance settings, trace clocks, snapshots, options, buffer size, and current tracer.

## Control Flow

The script changes to `/sys/kernel/tracing`, runs a sequence of assertions, prints a detailed failure message and exits on the first mismatch, and exits zero if all checks pass.

## Dependencies

It depends on tracefs being mounted at `/sys/kernel/tracing`, the corresponding bootconfig having been applied, shell utilities such as `cat`, `sed`, and `grep`, and kernel support for the traced events/options being checked.

## Integration Points

This is a ktest bootconfig example verifier. It pairs with the sibling bootconfig file to confirm kernel tracing state after boot.

## Risks

Exact string and mask checks are sensitive to kernel formatting changes. Some expectations are architecture-specific, including trace clock strings. The script stops at the first failure, so multiple mismatches require repeated runs to enumerate.

## Test/Build Signals

Exit status zero means all tracing settings matched. Any mismatch prints `FAILED:` with the file, observed content, and expected pattern or value.
