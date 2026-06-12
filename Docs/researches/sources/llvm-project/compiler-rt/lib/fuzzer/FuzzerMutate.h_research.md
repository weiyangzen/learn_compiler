# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerMutate.h

## Purpose

`FuzzerMutate.h` declares `fuzzer::MutationDispatcher`, the central abstraction for mutating inputs. It exposes built-in mutations, optional custom mutator/crossover integration, dictionary support, mutation-sequence diagnostics, and helper APIs for users of `LLVMFuzzerMutate()`.

## Important APIs and Data Structures

- Public mutation entry points: `Mutate()`, `DefaultMutate()`, `MutateWithMask()`, and `CrossOver()`.
- Individual mutators cover byte insertion/deletion/change, bit flips, shuffling, integer changes, copy/crossover, manual dictionaries, compare-derived dictionaries, persistent auto dictionaries, and custom hooks.
- `struct Mutator` stores a member-function pointer and diagnostic name.
- Dictionaries include `ManualDictionary`, `PersistentAutoDictionary`, the recent compare deque, and current dictionary-entry sequence tracking.
- Buffers include `MutateInPlaceHere`, `MutateWithMaskTemp`, and `CustomCrossOverInPlaceHere`.

## Control Flow

The dispatcher is configured from `FuzzingOptions` and available external hooks. Callers start a mutation sequence, mutate in-place under a maximum size, execute the result, and record the sequence as successful only when new coverage is found. Masked mutation extracts selected bytes, mutates them, then writes them back.

## Dependencies

The header depends on `FuzzerDefs.h`, `FuzzerDictionary.h`, `FuzzerOptions.h`, and `FuzzerRandom.h`. The implementation adds corpus, trace, utility, and sanitizer-extension dependencies.

## Integration Points

`FuzzerLoop.cpp` owns one dispatcher for fuzzing. `FuzzerInterface.h` exposes `LLVMFuzzerMutate()` as a public hook backed by `DefaultMutate()`. `FuzzerTracePC` compare tables and manual dictionary parsing feed dictionary-based mutators.

## Risks

Member-function pointer tables must only contain methods with the expected signature. Dictionary entry pointers in `CurrentDictionaryEntrySequence` must remain valid until success recording. Custom crossover uses a separate buffer because custom code can reenter mutation and resize the default buffer.

## Test and Build Signals

Signals include successful unit tests for mutation boundaries, dictionary behavior, custom hook dispatch, mask-based mutation, sequence printing, and no assertions from oversize or empty mutation results.
