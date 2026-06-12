# Research: sources/gcc/libstdc++-v3/src/c++11/ios.cc

## Purpose
This file implements core `ios_base` runtime behavior: static flag definitions, callback registration, per-stream extensible storage management, and base-object move/swap support.

## Important APIs/Data Structures
It defines all static `ios_base::fmtflags`, `iostate`, `openmode`, and `seekdir` constants, plus `ios_base::Init` globals. Runtime methods include the constructor/destructor, `xalloc`, `register_callback`, `_M_grow_words`, `_M_call_callbacks`, `_M_dispose_callbacks`, `_M_move`, and `_M_swap`.

## Control Flow
`xalloc` atomically allocates unique extension indices. `_M_grow_words` validates the requested index, optionally allocates a larger `_Words` array with nothrow new, copies old entries, and on failure sets `badbit` and possibly throws `ios_failure`. Callback invocation walks a linked list and swallows exceptions, while disposal decrements reference counts and deletes nodes that reach zero.

## Dependencies
The file includes `<ios>` and `<limits>`, using `numeric_limits<int>::max()` to validate index growth. It also depends on internal atomic helpers and the `__throw_ios_failure` routine defined elsewhere in this source subtree.

## Integration Points
This is central infrastructure for every stream object, because `basic_ios` and higher-level streams embed `ios_base`. User extensions using `iword`, `pword`, `xalloc`, and event callbacks all depend on this implementation.

## Risks
Dynamic word-array growth and callback management both manipulate heap state on error paths, so leaks or stale pointers would be serious. The choice to suppress callback exceptions avoids unwinding but can hide user callback failures.

## Test/Build Signals
Important validation includes `xalloc` uniqueness, `iword`/`pword` growth beyond local storage, callback ordering and cleanup, and move/swap behavior that preserves stream extension state without double-freeing storage.
