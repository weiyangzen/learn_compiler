# Research: sources/linux/tools/testing/ktest/examples/bootconfigs/verify-tracing.sh

## Purpose

`verify-tracing.sh` validates a general tracing bootconfig example by checking global ftrace options, event enables, filters, kprobe instance events, trace instances, and sysctl-style tracing knobs.

## Important APIs/Data Structures

Helper functions `compare_file()`, `compare_file_partial()`, `file_contains()`, and, where needed, `compare_mask()` assert tracefs or procfs file contents. The script checks current_tracer, tracing options, buffer size, snapshot, trace clock, event enable/filter files, instance tracer state, ftrace_dump_on_oops, and traceoff_on_warning.

## Control Flow

The script changes to `/sys/kernel/tracing`, runs a sequence of assertions, prints a detailed failure message and exits on the first mismatch, and exits zero if all checks pass.

## Dependencies

It depends on tracefs being mounted at `/sys/kernel/tracing`, the corresponding bootconfig having been applied, shell utilities such as `cat`, `sed`, and `grep`, and kernel support for the traced events/options being checked.

## Integration Points

This is a ktest bootconfig example verifier. It pairs with the sibling bootconfig file to confirm kernel tracing state after boot.

## Risks

Exact string and mask checks are sensitive to kernel formatting changes. Exact values such as buffer size, event names, and sysctl values are brittle across kernel changes or preexisting tracing state. The script stops at the first failure, so multiple mismatches require repeated runs to enumerate.

## Test/Build Signals

Exit status zero means all tracing settings matched. Any mismatch prints `FAILED:` with the file, observed content, and expected pattern or value.
