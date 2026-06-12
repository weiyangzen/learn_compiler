# Research: sources/linux/tools/testing/selftests/rcutorture/bin/torture.sh

## Purpose
This file orchestrates long-running suites across rcutorture, locktorture, scftorture, scale tests, KASAN/KCSAN variants, allmodconfig, SRCU lockdep, optional Rust doctests, and post-run compression/reporting.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `usage`, `torture_one`, `torture_set`, `TORTURE_ALLOTED_CPUS`, `RCUTORTURE`.

## Control Flow
Parses suite toggles and duration/concurrency options, normalizes disabled debug modes, computes suite time slices, runs helper functions torture_one/torture_set for normal/KASAN/KCSAN variants, performs standalone build/SRCU/Rust/scale jobs, summarizes successes/failures, collapses KCSAN output, and compresses large debug artifacts.

## Dependencies
- rcutorture `functions.sh` helpers.
- external/helper commands `kvm.sh`, `mktestid.sh`, `kvm-again.sh`, `ip`, `ss`, `make`, `qemu`.

## Integration Points
- rcutorture result directories under `tools/testing/selftests/rcutorture/res`, CONFIGFRAG suites, qemu command files, and kvm recheck/parsing tools.

## Risks
- shell parsing is sensitive to whitespace, quoting, privileges, and missing external commands.
- long-running qemu/kernel builds can leave partial result directories; success depends on architecture-specific helper detection and expected console strings.

## Test/Build Signals
- exit status, result log summaries, Make.out/console.log diagnostics, and files such as `builtkernel`, `qemu-cmd`, `Warnings`, `*.diags`.
