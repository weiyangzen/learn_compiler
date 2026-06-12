# Research: sources/llvm-project/libc/src/string/memchr.cpp

## Purpose
- Implements or declares the LLVM libc `memchr` API surface for the `sources/llvm-project/libc/src/string` component.
- Source size: 28 line(s).

## Important APIs/Data Structures
- Function/API surface: `memchr`.

## Control Flow
- Structural signals: if: 1, return: 1.
- Notable helper calls/macros observed: `LIBC_CRASH_ON_NULLPTR`, `internal::find_first_character`.

## Dependencies
- Direct includes: `"src/string/memchr.h"`, `"src/__support/macros/config.h"`, `"src/__support/macros/null_check.h"`, `"src/string/string_utils.h"`, `"src/__support/common.h"`, `<stddef.h>`.

## Integration Points
- exported/declared symbol(s): `memchr`.
- direct include boundary: `"src/string/memchr.h"`, `"src/__support/macros/config.h"`, `"src/__support/macros/null_check.h"`, `"src/string/string_utils.h"`, `"src/__support/common.h"`, `<stddef.h>`.
- compiled inside `LIBC_NAMESPACE_DECL` so namespace configuration is provided externally.

## Risks
- overlap, alignment, zero-length, and target-feature assumptions are performance-critical.

## Test/Build Signals
- uses `LLVM_LIBC_FUNCTION`, so symbol generation follows libc entrypoint conventions.
- has 6 direct include(s), useful as a minimal compile-dependency signal.
- no tests were run for this research pass; validation is source/build-graph inspection only.
