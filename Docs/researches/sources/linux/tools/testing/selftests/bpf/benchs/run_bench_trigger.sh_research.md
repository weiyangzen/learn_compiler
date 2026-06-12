# Research: sources/linux/tools/testing/selftests/bpf/benchs/run_bench_trigger.sh

## Purpose
Runs default or user-selected kernel trigger benchmarks.

## Important APIs/data structures
`def_tests` lists usermode-count, kernel-count, syscall-count, fentry/fexit/fmodret, rawtp/tp, kprobe variants, and kretprobe variants. `PROD_CNT` can override producer count.

## Control flow
If no arguments are passed, it uses the default list; otherwise it treats arguments as test names. Each test runs `sudo ./bench -w2 -d5 -a -p$p trig-$t`, extracts the final summary, and prints an aligned line.

## Dependencies
Requires sudo, `./bench`, and the `trig-*` registrations from `bench_trigger.c`.

## Integration points
Provides a concise wrapper for kernel trigger overhead comparisons and respects external producer-count selection.

## Risks
Some trigger kinds require kernel support and may fail attach. Summary extraction is tied to common report formatting.

## Test/build signals
Success is one summary row per selected trigger name.
