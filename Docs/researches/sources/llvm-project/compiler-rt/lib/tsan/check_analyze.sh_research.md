# Research: sources/llvm-project/compiler-rt/lib/tsan/check_analyze.sh

## Purpose
Validates that hot TSan runtime functions keep expected low-overhead assembly shape.

## Important APIs/Data Structures
The script wraps `analyze_libtsan.sh`, defines `check`, and enforces counts for `rsp`, `push`, `pop`, and `call` fields.

## Control Flow
It runs the analyzer on one binary, prints metrics, then verifies read/write hooks have one stack-reference pattern and no push/pop/call, while function entry/exit have no stack references, push/pop, or calls.

## Dependencies
Depends on the sibling analyzer script and the same toolchain utilities it requires.

## Integration Points
Acts as a performance regression gate for generated TSan hot paths.

## Risks
Checks are pattern-based and can fail on benign backend changes; the file itself instructs maintainers to run benchmarks before updating expected values.

## Test/Build Signals
Test signal is `LGTM` on success or a `FAILED` line identifying the violated metric.
