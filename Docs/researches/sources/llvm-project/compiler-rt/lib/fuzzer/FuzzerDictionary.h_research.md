# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerDictionary.h

## Purpose
This header defines libFuzzer's dictionary data structures: bounded byte words, dictionary entries with usage statistics, and the fixed-capacity dictionary container used by mutation logic.

## Important APIs and Data Structures
`FixedWord<kMaxSizeT>` stores a byte array and an 8-bit size; `Word` is `FixedWord<64>`. `DictionaryEntry` wraps a `Word`, optional `PositionHint`, use count, success count, and printing support. `Dictionary` stores up to `kMaxDictSize` entries in a fixed array and exposes `ContainsWord`, iterators, `operator[]`, `push_back`, `clear`, `empty`, and `size`. Parser declarations are `ParseOneDictionaryEntry` and `ParseDictionaryFile`.

## Control Flow
`FixedWord::Set` asserts size bounds and copies bytes when nonempty. `Dictionary::push_back` silently ignores additions beyond capacity. `DictionaryEntry::Print` emits escaped ASCII bytes and optional position hints. Parsing control flow is implemented elsewhere but returns boolean success and fills `Unit` vectors.

## Dependencies
It depends on `FuzzerDefs.h`, `FuzzerIO.h`, `FuzzerUtil.h`, `<algorithm>`, and `<limits>`. Printing relies on libFuzzer's `Printf` and `PrintASCII`.

## Integration Points
`FuzzerDriver.cpp` parses `-dict` files into `Unit` values, filters entries that fit in `Word`, and passes them to `MutationDispatcher`. Mutation code tracks use/success counts and may honor position hints when inserting or replacing dictionary words.

## Risks
The fixed maximum word size and dictionary size are deliberate bounds; oversized entries are skipped by driver-side filtering or rejected by assertions. Silent capacity exhaustion can hide large dictionary truncation unless verbosity or tests check sizes. Linear `ContainsWord` is acceptable for bounded dictionaries but should not be used as an unbounded lookup.

## Test and Build Signals
Signals include successful dictionary-file parsing, correct escaping/printing of binary words, mutation tests showing manual dictionary entries influence generated inputs, and no assertions for valid entries up to 64 bytes.
