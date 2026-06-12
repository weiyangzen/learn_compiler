# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerMain.cpp

## Purpose
Provides the default executable `main` for libFuzzer-linked targets. It bridges the user-defined `LLVMFuzzerTestOneInput` C symbol to the internal `FuzzerDriver`.

## Important APIs and Data Structures
Declares `LLVMFuzzerTestOneInput(const uint8_t *, size_t)` and exports `main` with `ATTRIBUTE_INTERFACE`. No local data structures are introduced.

## Control Flow
`main` receives `argc`/`argv` and immediately calls `fuzzer::FuzzerDriver(&argc, &argv, LLVMFuzzerTestOneInput)`. All option parsing, corpus setup, and loop execution happen outside this file.

## Dependencies
Includes `FuzzerDefs.h` and `FuzzerPlatform.h`; the driver declaration is supplied through those internal headers. The target object must define the mandatory callback symbol.

## Integration Points
This file is the normal link-time entrypoint for libFuzzer executables. Alternative entrypoints are provided by the AFL and standalone drivers in the listed auxiliary files.

## Risks
The file intentionally assumes `LLVMFuzzerTestOneInput` exists; missing targets fail at link time. Any alternate `main` conflicts with this one unless the target links a no-main runtime variant.

## Test and Build Signals
A successful libFuzzer binary links this `main` with a target callback and enters `FuzzerDriver`. Main-less runtime configurations should exclude this file.
