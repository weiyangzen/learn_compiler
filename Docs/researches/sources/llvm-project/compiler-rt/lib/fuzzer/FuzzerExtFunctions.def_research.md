# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerExtFunctions.def

## Purpose
This `.def` file is the single source of truth for optional external functions that libFuzzer may call when they are available in the linked process. It covers user extension hooks and sanitizer runtime hooks.

## Important APIs and Data Structures
Each record uses `EXT_FUNC(name, return_type, function_signature, warn_if_missing)`. Listed hooks include `LLVMFuzzerInitialize`, `LLVMFuzzerCustomMutator`, `LLVMFuzzerCustomCrossOver`, LeakSanitizer controls, sanitizer crash/report/symbolization functions, malloc/free hooks, allocator purge/profile functions, and MemorySanitizer unpoison/interceptor-check helpers.

## Control Flow
There is no standalone control flow. The file is included repeatedly with different `EXT_FUNC` macro definitions to declare struct members, weak symbols, default Windows fallbacks, dlsym lookups, and constructor assignments.

## Dependencies
It depends on includers defining `EXT_FUNC` with the documented four-argument signature. Function signatures depend on sanitizer runtimes and libFuzzer's public extension ABI.

## Integration Points
`FuzzerExtFunctions.h` uses it to define `ExternalFunctions` fields. Platform implementations use it to resolve fields through weak symbols, `dlsym`, or Windows alternate names. `FuzzerDriver.cpp` and runtime logic consult the populated `EF` table before calling optional hooks.

## Risks
Adding or changing entries affects all macro includers and all supported platforms. Incorrect signatures can produce ABI mismatches that compile but crash at runtime. Setting `warn_if_missing` too aggressively can produce noisy warnings for intentionally optional sanitizer functions.

## Test and Build Signals
Signals include successful compilation of every platform resolver, expected warnings for required-but-missing sanitizer hooks, custom mutator/crossover discovery in driver logs, and sanitizer-assisted features degrading gracefully when optional hooks are null.
