# Research: sources/linux/tools/perf/bench/futex.c

## Purpose
This file provides shared futex hash-bucket configuration and reporting helpers for perf futex benchmarks.

## Important APIs/Data Structures
- `futex_set_nbuckets_param(struct bench_futex_parameters *params)` requests a futex hash bucket mode through `prctl(PR_FUTEX_HASH, PR_FUTEX_HASH_SET_SLOTS, ...)`.
- `futex_print_nbuckets(struct bench_futex_parameters *params)` queries and prints the active futex hash bucket mode.
- Local fallback definitions provide `PR_FUTEX_HASH` and set/get subcommands if headers lack them.

## Control Flow
Setting returns immediately when `params->nbuckets < 0`; otherwise it issues the prctl and exits on failure. Printing queries the active slot count. If the user requested a value, it verifies the kernel reports that value and then formats either global hash or explicit bucket count. Without a request, it reports global hashing or auto-resized bucket count depending on the query result.

## Dependencies
The file depends on `futex.h` for `struct bench_futex_parameters`, `prctl`, errno, stdio/stdlib, and `err()` for fatal error handling.

## Integration Points
Futex benchmarks call these helpers after option parsing and in their summaries, making futex hash mode consistent across hash, wake, wake-parallel, requeue, and lock-pi workloads.

## Risks
The `PR_FUTEX_HASH` interface is kernel-specific; unsupported kernels lead to fatal errors when a bucket count is requested or queried unsuccessfully. `asprintf()` allocation failure is fatal. The helper validates requested bucket count strictly against the query result, so kernel auto-adjustment is treated as a benchmark setup failure.

## Test/Build Signals
Build signal is successful compilation even when libc headers lack `PR_FUTEX_HASH` constants. Runtime signals include correct summary text for default global/auto modes and failure diagnostics when requested bucket modes cannot be applied.
