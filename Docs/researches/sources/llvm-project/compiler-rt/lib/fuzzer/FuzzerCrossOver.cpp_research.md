# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerCrossOver.cpp

## Purpose
This file implements libFuzzer's default crossover mutation, which combines byte ranges from two existing inputs into one output buffer.

## Important APIs and Data Structures
The only defined API is `MutationDispatcher::CrossOver(const uint8_t *Data1, size_t Size1, const uint8_t *Data2, size_t Size2, uint8_t *Out, size_t MaxOutSize)`. It uses `Random` through the dispatcher's `Rand` member and writes a new byte sequence into the caller-provided `Out` buffer.

## Control Flow
The function asserts that at least one input is nonempty, randomly shrinks the maximum output length to `[1, MaxOutSize]`, then alternates between input 1 and input 2. On each turn it copies a random nonempty chunk from the current input while space and input bytes remain, updates positions, switches to the other input, and stops when the output is full or both inputs are exhausted.

## Dependencies
It depends on `FuzzerDefs.h`, `FuzzerMutate.h`, `FuzzerRandom.h`, and `<cstring>` for `memcpy`. The surrounding `MutationDispatcher` class and random-number semantics are declared outside this file.

## Integration Points
The mutation dispatcher calls this implementation when `-cross_over=1` and it selects another corpus entry through `InputCorpus`. User-supplied `LLVMFuzzerCustomCrossOver` can provide an alternate crossover path through external function hooks.

## Risks
`MaxOutSize` must be nonzero before `Rand(MaxOutSize)` is called. The algorithm is intentionally simple and may produce outputs dominated by one input if the other is empty or consumed early. Because chunks are copied verbatim, grammar-aware targets usually need dictionary or custom mutator support for stronger structure preservation.

## Test and Build Signals
Signals include successful mutation unit tests, outputs never exceeding `MaxOutSize`, nonzero output size for valid calls, and fuzzing runs showing crossover-generated children occasionally increasing coverage.
