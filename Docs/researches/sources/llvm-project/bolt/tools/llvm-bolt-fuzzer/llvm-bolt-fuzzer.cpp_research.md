# Research: sources/llvm-project/bolt/tools/llvm-bolt-fuzzer/llvm-bolt-fuzzer.cpp

## Purpose
This file implements a libFuzzer entry point that fuzzes BOLT `RewriteInstance` on in-memory ELF64 little-endian inputs.

## Important APIs/data structures
It exposes `LLVMFuzzerTestOneInput` and `LLVMFuzzerInitialize`, manipulates `opts::OutputFilename` and `opts::Lite`, uses `MemoryBuffer`, `createBinary`, `ELF64LEObjectFile`, and `RewriteInstance`.

## Control flow
Each fuzz input is rejected unless it starts with ELF magic, parsed into an LLVM binary, filtered to ELF64LE object files, used to create a `RewriteInstance`, and run with errors consumed. Initialization registers all configured BOLT targets.

## Dependencies
It depends on libFuzzer ABI, BOLT rewrite library, LLVM command-line globals, target initialization, and object parsing.

## Integration points
The fuzzer exercises the same rewrite pipeline as `llvm-bolt` while avoiding fuzzing `createBinary` beyond minimal valid ELF inputs.

## Risks
Global option mutation persists across fuzz iterations, although the target sets the needed options each call. The fake `argv` has one element and no output path beyond `/dev/null`.

## Test/build signals
Fuzzer success is crash-free execution; invalid input is expected to return zero after consuming parse errors.
