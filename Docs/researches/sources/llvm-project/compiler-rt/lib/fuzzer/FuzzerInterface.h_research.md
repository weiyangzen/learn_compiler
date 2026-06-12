# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerInterface.h

## Purpose
Defines the public C ABI between libFuzzer and fuzz targets. It intentionally keeps the interface thin and stable so targets generally only need to define `LLVMFuzzerTestOneInput`.

## Important APIs and Data Structures
Declares `LLVMFuzzerTestOneInput`, optional `LLVMFuzzerInitialize`, optional `LLVMFuzzerCustomMutator`, optional `LLVMFuzzerCustomCrossOver`, and libFuzzer-provided `LLVMFuzzerMutate`. `FUZZER_INTERFACE_VISIBILITY` maps to `__declspec(dllexport)` on Windows and default ELF/Mach-O visibility elsewhere.

## Control Flow
There is no runtime flow in the header. The driver calls initialization once, repeatedly calls `LLVMFuzzerTestOneInput`, and the mutation dispatcher conditionally calls custom mutator/crossover entrypoints if resolved.

## Dependencies
Only standard C headers `stddef.h` and `stdint.h` are required. C++ consumers are wrapped in `extern "C"` to preserve symbol names.

## Integration Points
`FuzzerMain.cpp` passes `LLVMFuzzerTestOneInput` into `FuzzerDriver`; `FuzzerMutate.cpp` invokes custom mutation hooks; AFL and standalone drivers also consume this ABI.

## Risks
Targets must return `0` from `LLVMFuzzerTestOneInput`; libFuzzer asserts only `0` or `-1` in callback execution. Custom mutators must be deterministic by seed and must not return sizes larger than maximum limits.

## Test and Build Signals
Compile/link failures against fuzz targets reveal missing mandatory symbols. Custom mutator and crossover tests should verify size bounds and deterministic behavior.
