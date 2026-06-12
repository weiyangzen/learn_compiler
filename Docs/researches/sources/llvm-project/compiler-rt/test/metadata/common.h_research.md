# Research: sources/llvm-project/compiler-rt/test/metadata/common.h

## Purpose

`sources/llvm-project/compiler-rt/test/metadata/common.h` is a shared header for nearby sanitizer metadata tests. It centralizes helpers, declarations, or macros that the listed tests use to trigger and observe sanitizer instrumentation.

## Important APIs and Data Structures

Functions/entry points: `main`, `consume`, `consume_uleb128`, `__sanitizer_metadata_covered_add`, `__sanitizer_metadata_covered_del`, `__sanitizer_metadata_atomics_add`, `__sanitizer_metadata_atomics_del`.

Notable globals or test data: `nullptr`, `v`, `val`, `shift`, `cur`, `kSanitizerBinaryMetadataUARHasSize`, `meta_version`, `version_base`, `offset_ptr_sized`, `base`, `offset`, `features`, `and 1 more`.

Sanitizer/runtime APIs exercised: `__sanitizer_metadata_covered_add`, `__sanitizer_metadata_covered_del`, `__sanitizer_metadata_atomics_add`, `__sanitizer_metadata_atomics_del`.

External C/C++/POSIX APIs under test: `memcpy`.

Headers show dependencies on `assert.h`, `stdint.h`, `stdio.h`, `string.h`.

Preprocessor feature switches/macros include `FN`.

## Control Flow

The header has no standalone runtime flow. Including test files consume its declarations/macros, then their own `main` or callbacks invoke the helper behavior under sanitizer instrumentation.

## Dependencies

Headers: `assert.h`, `stdint.h`, `stdio.h`, `string.h`.

## Integration Points

Integrated by textual inclusion from sibling tests, sharing helper declarations without creating a standalone test binary. Connects to sanitizer coverage metadata callbacks and instrumentation emitted by the compiler.

## Risks

Main risks are stale FileCheck text, missing initialization assumptions, and sanitizer behavior changing without updating the lit expectations.

## Test and Build Signals

Build/test signal is successful inclusion or compilation in the surrounding compiler-rt lit/CMake suite; no standalone `RUN` line is visible in this file.
