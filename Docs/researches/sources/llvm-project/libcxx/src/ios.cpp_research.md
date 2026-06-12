# Research: sources/llvm-project/libcxx/src/ios.cpp

## Purpose

`ios.cpp` implements core `ios_base` runtime behavior for libc++: iostream error category support, `ios_base::failure`, static flag definitions, locale handling, callback registration, extensible `iword`/`pword` storage, state clearing, copy/move/swap mechanics, and `sync_with_stdio()`.

## Important APIs and Data Structures

- `__iostream_category` implements the `iostream_category()` error category.
- `ios_base::failure` constructors and destructor wrap `system_error`.
- Static constants define `fmtflags`, `iostate`, and `openmode` values.
- `ios_base::__xindex_` backs `xalloc()` and is atomic when C atomics and threads are available.
- `__ios_new_cap<_Tp>()` computes growth capacity for callback and word arrays.
- `iword()`, `pword()`, and `register_callback()` manage dynamic arrays allocated with `malloc`/`realloc`.
- `init()`, `copyfmt()`, `move()`, `swap()`, `clear()`, `imbue()`, `getloc()`, and destructor implement `ios_base` lifecycle and state.

## Control Flow

`iostream_category()` returns a constinit static category object protected from destruction. `iword()` and `pword()` grow their arrays on demand, zero-initialize new slots, and set `badbit` with a static fallback on allocation failure. `register_callback()` grows callback and index arrays and appends entries. Destruction calls erase callbacks, destroys the locale if initialized, and frees dynamic arrays.

`copyfmt()` first allocates any required replacement storage, then copies formatting state, locale, callbacks, and word arrays without copying stream buffer, exception mask, or current state. `move()` transfers dynamic storage from an initialized source into an uninitialized destination. `clear()` sets `badbit` when no stream buffer exists and throws failure if the new state intersects the exception mask.

## Dependencies

The file includes libc++ config and locale internals, `<algorithm>`, `<ios>`, `<limits>`, `<memory>`, `<new>`, `<stdlib.h>`, `<string>`, and `include/config_elast.h`. It relies on libc++ macros for ABI annotations and macro push/pop hygiene.

## Integration Points

This is a central implementation file for `<ios>` and every standard stream type layered on `ios_base`. It connects `std::iostream_category`, `std::io_errc`, stream exception behavior, locale propagation via callbacks, `xalloc` extension storage used by manipulators and libraries, and initialization performed by concrete stream classes.

## Risks

Dynamic array growth must avoid integer overflow and preserve existing state on allocation failure. `pword()` computes new capacity using the integer-word capacity argument, which is subtle and worth preserving or auditing carefully. Callback order is reverse registration order and affects observable behavior. The destructor has a guard for improperly initialized objects; removing it can reintroduce undefined behavior.

## Test and Build Signals

Build signals include successful libc++ source builds with and without threads, exceptions, and `_LIBCPP_ELAST`. Runtime signals include tests for `xalloc`, `iword`, `pword`, callback order, `imbue` and `erase_event`, `copyfmt` exception safety, `clear()` throwing behavior, `ios_base::failure` category/message text, and `sync_with_stdio()` returning the previous state.
