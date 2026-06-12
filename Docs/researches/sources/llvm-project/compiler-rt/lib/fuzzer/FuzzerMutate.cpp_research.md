# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerMutate.cpp

## Purpose
Implements libFuzzer's mutation dispatcher, including built-in byte mutations, dictionary mutations, compare-guided mutations, custom mutator hooks, and cross-over operations.

## Important APIs and Data Structures
Defines `MutationDispatcher` methods from `FuzzerMutate.h`. Important state includes `DefaultMutators`, active `Mutators`, manual and persistent dictionaries, current mutation/dictionary sequences, compare dictionary ring entries, cross-over input, and temporary buffers.

## Control Flow
Construction populates default mutators and replaces/extends them with user custom mutator or crossover hooks when available. `MutateImpl` randomly tries mutators up to 100 times, records the successful mutator, enforces `MaxSize`, and normalizes to ASCII if requested. Dictionary operations either insert or overwrite words, optionally with position hints from comparison observations. Successful dictionary entries are promoted into the persistent auto dictionary.

## Dependencies
Uses listed `FuzzerMutate.h`, `FuzzerOptions.h`, `FuzzerTracePC.h`, and utility APIs such as `ToASCII` and `SearchMemory`. Custom hooks come from sanitizer extension function resolution.

## Integration Points
`FuzzerLoop.cpp` invokes `Mutate`, `MutateWithMask`, and `RecordSuccessfulMutationSequence`. `LLVMFuzzerMutate` exposes `DefaultMutate` to custom mutators. Compare tables populated in `FuzzerTracePC.cpp` drive `Mutate_AddWordFromTORC`.

## Risks
Mutators operate in-place and rely on strict size assertions. Custom hooks can violate determinism or size contracts. `MutateWithMask` preserves input size even if the temporary mutation shrinks masked bytes.

## Test and Build Signals
Mutation unit tests should cover size bounds, ASCII mode, dictionary insertion/overwrite, custom mutator paths, cross-over, and compare-guided dictionary generation.
