# Research: sources/gperf/tests/jstest1.gperf

## Purpose

This file is the baseline syntax-validation fixture for gperf output that returns plain strings. It is designed to be regenerated under many option combinations and compiled immediately.

## Important APIs/data structures

The data surface is a raw keyword list followed by an inline `main` that calls either `in_word_set` or `Perfect_Hash::in_word_set` depending on `CPLUSPLUS_TEST`. The `testdata[]` array includes both a guaranteed miss (`bogus`) and all expected hits.

## Control flow

`Makefile.in` invokes the `validate` helper on this file with a large matrix of language modes and options such as `-c`, `-C`, `-E`, `-G`, `-D`, `-P`, and renamed symbols. The generated source is compiled and executed each time.

## Dependencies

It depends on gperf, `validate`, the host C and C++ compilers, and standard headers `stdlib.h` and `string.h` included in the inline trailer.

## Integration points

This is the anchor fixture for `check-lang-syntax`, proving that many emitter combinations still generate compilable lookup code with the simplest return type.

## Risks

Because it is exercised across many gperf modes, even a small syntax incompatibility can fan out into many failing configurations. The inline code also assumes specific generated function names unless remapped carefully.

## Test/build signals

The signal is dynamic rather than diff-based: every `validate` invocation in `check-lang-syntax` must compile and run the generated program successfully.
