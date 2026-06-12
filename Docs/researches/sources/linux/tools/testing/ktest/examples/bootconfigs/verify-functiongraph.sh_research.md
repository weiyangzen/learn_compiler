# Research: sources/linux/tools/testing/ktest/examples/bootconfigs/verify-functiongraph.sh

## Purpose

`verify-functiongraph.sh` checks that a function-graph bootconfig example configured function graph tracing and kprobe-triggered trace on/off controls correctly.

## Important APIs/Data Structures

Helper functions `compare_file()`, `compare_file_partial()`, `file_contains()`, and, where needed, `compare_mask()` assert tracefs or procfs file contents. The script checks tracing_on, current_tracer, kprobe event enable files, kprobe triggers, and kprobe_events definitions for start/end events.

## Control Flow

The script changes to `/sys/kernel/tracing`, runs a sequence of assertions, prints a detailed failure message and exits on the first mismatch, and exits zero if all checks pass.

## Dependencies

It depends on tracefs being mounted at `/sys/kernel/tracing`, the corresponding bootconfig having been applied, shell utilities such as `cat`, `sed`, and `grep`, and kernel support for the traced events/options being checked.

## Integration Points

This is a ktest bootconfig example verifier. It pairs with the sibling bootconfig file to confirm kernel tracing state after boot.

## Risks

Exact string and mask checks are sensitive to kernel formatting changes. The expected probed function name is kernel-version/config dependent. The script stops at the first failure, so multiple mismatches require repeated runs to enumerate.

## Test/Build Signals

Exit status zero means all tracing settings matched. Any mismatch prints `FAILED:` with the file, observed content, and expected pattern or value.
