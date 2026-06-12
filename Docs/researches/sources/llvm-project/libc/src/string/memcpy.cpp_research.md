# Research: sources/llvm-project/libc/src/string/memcpy.cpp

## Purpose
- Implements or declares the LLVM libc `memcpy` API surface for the `sources/llvm-project/libc/src/string` component.
- Source size: 28 line(s).

## Important APIs/Data Structures
- Function/API surface: `memcpy`.

## Control Flow
- Structural signals: if: 1, return: 1.
- Notable helper calls/macros observed: `LIBC_CRASH_ON_NULLPTR`, `inline_memcpy`.

## Dependencies
- Direct includes: `"src/string/memcpy.h"`, `"src/__support/common.h"`, `"src/__support/macros/config.h"`, `"src/__support/macros/null_check.h"`, `"src/string/memory_utils/inline_memcpy.h"`.

## Integration Points
- exported/declared symbol(s): `memcpy`.
- direct include boundary: `"src/string/memcpy.h"`, `"src/__support/common.h"`, `"src/__support/macros/config.h"`, `"src/__support/macros/null_check.h"`, `"src/string/memory_utils/inline_memcpy.h"`.
- compiled inside `LIBC_NAMESPACE_DECL` so namespace configuration is provided externally.

## Risks
- overlap, alignment, zero-length, and target-feature assumptions are performance-critical.

## Test/Build Signals
- uses `LLVM_LIBC_FUNCTION`, so symbol generation follows libc entrypoint conventions.
- has 5 direct include(s), useful as a minimal compile-dependency signal.
- no tests were run for this research pass; validation is source/build-graph inspection only.
