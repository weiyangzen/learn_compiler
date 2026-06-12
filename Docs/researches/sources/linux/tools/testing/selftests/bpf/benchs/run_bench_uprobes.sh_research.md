# Research: sources/linux/tools/testing/selftests/bpf/benchs/run_bench_uprobes.sh

## Purpose
Runs user-space probe trigger benchmarks, including uprobes, uretprobes, and USDT variants.

## Important APIs/data structures
Iterates over `usermode-count`, `syscall-count`, uprobe/uretprobe instruction targets `nop`, `push`, `ret`, `nop5`, and USDT `nop`/`nop5`.

## Control flow
For each test, it runs `sudo ./bench -w2 -d5 -a trig-$i`, extracts the final summary with `tail` and `cut`, and prints an aligned result.

## Dependencies
Requires sudo, `./bench`, and the usermode `trig-*` benchmark registrations. `nop5` and USDT variants depend on architecture/compiler support in `bench_trigger.c`.

## Integration points
Focused harness for the usermode half of `bench_trigger.c`.

## Risks
Uprobe and USDT attachment support varies by kernel, libbpf, binary format, and architecture. Output extraction is format-sensitive.

## Test/build signals
Success is a row per probe variant with no attach or skeleton load failures.
