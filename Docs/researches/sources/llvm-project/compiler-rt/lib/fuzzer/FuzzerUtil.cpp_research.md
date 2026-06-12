# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerUtil.cpp

## Purpose
Implements common non-platform-specific utility functions for printing inputs, ASCII normalization, dictionary parsing, base64 encoding, symbolization wrappers, stack/memory reporting, CPU count, and a simple hash.

## Important APIs and Data Structures
Exports `PrintHexArray`, `PrintASCII`, `ToASCII`, `IsASCII`, `ParseDictionaryFile`, `Base64`, `DescribePC`, `PrintPC`, `PrintStackTrace`, `PrintMemoryProfile`, `NumberOfCpuCores`, and `SimpleFastHash`. A `SymbolizeMutex` serializes sanitizer symbolization/stack calls.

## Control Flow
Dictionary parsing reads lines, skips whitespace and comments, parses quoted entries with `\\`, `\"`, and `\xAB` escapes, and rejects invalid lines. Symbolization functions try to acquire the mutex and fall back when sanitizer symbolizer functions are unavailable.

## Dependencies
Uses listed `FuzzerUtil.h` and `FuzzerInternal.h`, plus IO printing and sanitizer extension functions.

## Integration Points
Used across the loop, mutation, trace, merge, and diagnostics paths for input display, dictionary handling, artifact base64 output, PC descriptions, and hashing memmem entries.

## Risks
Dictionary parser accepts a deliberately narrow format. Symbolization can return a placeholder if the mutex is busy, producing less precise diagnostics under concurrent callbacks.

## Test and Build Signals
Tests should cover dictionary syntax, ASCII conversion, base64 output, PC fallback behavior, and hash stability.
