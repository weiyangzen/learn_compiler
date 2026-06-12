# Research: sources/gcc/libsanitizer/asan/asan_init_version.h

## Purpose
This header defines the versioned ASan initialization-ABI guard symbol used to ensure instrumented objects link only against a compatible runtime. It documents the historical ABI changes that required version bumps.

## Important APIs/Data Structures
The only exported interface is the macro alias `__asan_version_mismatch_check`, which resolves to either `_v8` or `_v9` depending on target word size and Android. The surrounding comment block is effectively part of the contract because it records what changed across ABI versions one through nine.

## Control Flow
There is no runtime control flow here. The symbol alias is resolved at compile time, and the linker enforces compatibility by requiring instrumented code and runtime to agree on the versioned mismatch-check symbol name.

## Dependencies
The header depends on `sanitizer_platform.h` for `SANITIZER_WORDSIZE` and `SANITIZER_ANDROID`. It also assumes the runtime defines the selected versioned symbol elsewhere.

## Integration Points
Compiler-instrumented code includes or references this ABI guard during startup linkage. The global-registration and stack-layout comments show that changes in structures like `__asan_global` and stack frame descriptors are reflected here, so this header ties many runtime data contracts back to a single linker-level compatibility mechanism.

## Risks
If a real ABI change happens without updating this mapping, incompatible objects could link and fail at runtime in hard-to-debug ways. Conversely, unnecessary version bumps would cause avoidable link failures across otherwise compatible binaries.

## Test/Build Signals
The primary signal is link-time: mismatched instrumented objects should fail to resolve the expected versioned symbol. The Android-specific `v9` split also serves as a build-time guard for the 32-bit Android dynamic-shadow ABI transition.
