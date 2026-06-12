# Research: sources/gcc/libitm/common.h

## Purpose
Provides foundational internal macros and allocator declarations shared across libitm implementation files. It is intentionally small and acts as the lowest-level common header for visibility attributes, branch prediction hints, and libitm-private memory allocation helpers.

## Important APIs/Data Structures
Defines `UNUSED`, `ALWAYS_INLINE`, `HIDDEN`, `likely`, and `unlikely`. The significant declarations are `xmalloc`, `xcalloc`, and `xrealloc`, all in namespace `GTM`, with the `separate_cl` parameter exposing cache-line-sensitive allocation intent.

## Control Flow
There is no runtime control flow in the header itself; it standardizes compiler attributes and exports allocator signatures consumed elsewhere. Callers use the macros for code generation hints and use the allocator functions to avoid depending on external C++ allocation behavior.

## Dependencies
Depends on compiler support for GNU-style attributes and builtins such as `__builtin_expect`. Runtime files such as `beginend.cc` and `clone.cc` rely on the allocator declarations, while many implementation files inherit visibility and prediction macros from this header chain.

## Integration Points
This header is a glue layer between configuration results like `HAVE_ATTRIBUTE_VISIBILITY` and the rest of the runtime code. The allocator declarations specifically support the transactional allocator wrappers by giving libitm its own internal allocation path distinct from user-visible `new`/`delete`.

## Risks
Because these macros are globally reused, mistakes here have wide blast radius: visibility changes alter exported symbol sets, and allocator signature drift breaks many translation units at once. The `separate_cl` contract is also subtle because callers may rely on cache-line isolation properties that are implemented elsewhere.

## Test/Build Signals
Compilation across many libitm units is the main build signal because this header sits early in the include graph. Runtime tests involving internal object allocation, symbol visibility, and target-specific inline assembly consumers can expose integration mistakes indirectly.
