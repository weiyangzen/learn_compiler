# Research: sources/linux/include/linux/hidden.h

## Purpose
This header pushes GCC symbol visibility to `hidden` for code that wants link-time symbol resolution without dynamic preemption semantics when building position-independent code.

## Important APIs/Data Structures
There are no structures or callable APIs. The operational item is `#pragma GCC visibility push(hidden)`.

## Control Flow
Including this header changes subsequent declarations/definitions in the translation unit until a matching visibility pop appears elsewhere. It affects compiler and linker symbol visibility, not runtime logic.

## Dependencies
It depends on GCC-compatible pragma support and is meaningful in builds using `-fPIC` or related position-independent modes.

## Integration Points
Architecture or build glue can include it before declarations that should avoid GOT-indirected externally visible references.

## Risks
Visibility is a lexical compiler state. Including it without a matching pop, or in a broad scope, can unintentionally hide symbols that need external linkage. Non-GCC compilers must support compatible pragmas.

## Test/Build Signals
Build failures or missing exported symbols are the primary signals. Object inspection with symbol visibility tools can confirm that intended symbols are hidden and required exports remain visible.
