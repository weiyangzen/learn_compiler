# Research: sources/llvm-project/libc/src/string/memmove.cpp

## Purpose
- Implements or declares the LLVM libc `memmove` API surface for the `sources/llvm-project/libc/src/string` component.
- Source size: 37 line(s).

## Important APIs/Data Structures
- Function/API surface: `memmove`.

## Control Flow
- Structural signals: if: 3, return: 2.
- Notable helper calls/macros observed: `LIBC_CRASH_ON_NULLPTR`, `bloat`, `inline_memmove_small_size`, `is_disjoint`, `inline_memcpy`, `inline_memmove_follow_up`.

## Dependencies
- Direct includes: `"src/string/memmove.h"`, `"src/__support/macros/config.h"`, `"src/__support/macros/null_check.h"`, `"src/string/memory_utils/inline_memcpy.h"`, `"src/string/memory_utils/inline_memmove.h"`, `<stddef.h>`.

## Integration Points
- exported/declared symbol(s): `memmove`.
- direct include boundary: `"src/string/memmove.h"`, `"src/__support/macros/config.h"`, `"src/__support/macros/null_check.h"`, `"src/string/memory_utils/inline_memcpy.h"`, `"src/string/memory_utils/inline_memmove.h"`, `<stddef.h>`.
- compiled inside `LIBC_NAMESPACE_DECL` so namespace configuration is provided externally.

## Risks
- overlap, alignment, zero-length, and target-feature assumptions are performance-critical.

## Test/Build Signals
- uses `LLVM_LIBC_FUNCTION`, so symbol generation follows libc entrypoint conventions.
- has 6 direct include(s), useful as a minimal compile-dependency signal.
- no tests were run for this research pass; validation is source/build-graph inspection only.
