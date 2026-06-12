# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerExtFunctionsWindows.cpp

## Purpose
This file implements `ExternalFunctions` resolution for Windows. It supports MSVC alternate-name linking and Clang weak-alias-style lookup so optional libFuzzer and sanitizer hooks can be detected at runtime.

## Important APIs and Data Structures
For each `.def` entry the file defines a `NAME##Def` fallback that prints an error and exits if called, declares an alternate external function name, and uses `GetFnPtr` to return null when the actual function address equals the fallback. `GET_FUNCTION_ADDRESS` abstracts MSVC `&fn` versus Clang `__builtin_function_start(fn)`.

## Control Flow
Macro expansion creates fallback/default symbols and linker alternates. During construction, each real function address is compared with its fallback address. Matching addresses mean the external function is unavailable; different addresses mean a real definition was linked.

## Dependencies
The code is guarded by `LIBFUZZER_WINDOWS`. It depends on `FuzzerPlatform.h`, `FuzzerExtFunctions.h`, `FuzzerIO.h`, `<stdlib.h>`, MSVC `#pragma comment(linker, "/alternatename:...")`, and architecture-specific symbol prefixing.

## Integration Points
This is the Windows resolver for the same `EF` table used by the rest of libFuzzer. It lets Windows targets optionally provide custom mutators, initialization, sanitizer hooks, and report functions without changing the common driver code.

## Risks
Symbol decoration and alternate-name behavior differ between x86 and x64 and between MSVC and Clang, making the prefix and address macros sensitive. Accidentally calling a fallback function exits the process, so callers still need to respect null pointer results from `ExternalFunctions`.

## Test and Build Signals
Signals include successful MSVC and Clang Windows builds, correct null detection for absent hooks, non-null detection for linked hooks, and no unresolved external errors for optional sanitizer functions.
