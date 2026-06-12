# Research: sources/linux/tools/lib/subcmd/subcmd-util.h

## Purpose
Provides small allocation, reporting, and string-append utilities used across `libsubcmd`.

## Important APIs/Data Structures
Inline helpers include `report()`, `die()`, `xrealloc()`, and `astrcat()`. Macros include `zfree`, `alloc_nr`, `ALLOC_GROW`, and `astrcatf`.

## Control Flow
`die()` formats a fatal message and exits with 128. `ALLOC_GROW` expands arrays with a 1.5x-ish growth policy. `astrcat()` and `astrcatf()` allocate a new concatenated string and free the previous buffer.

## Dependencies
Includes `stdarg.h`, `stdlib.h`, `stdio.h`, and `linux/compiler.h`. Uses GNU `asprintf()`.

## Integration Points
Used throughout `subcmd` for dynamic arrays, path construction, and fatal errors.

## Risks
Macros evaluate some arguments multiple times or require no side effects, as documented for `ALLOC_GROW`. `zfree(ptr)` assumes `ptr` is an address of a pointer. `die()` exits immediately, which is appropriate for tools but not reusable library contexts.

## Test/Build Signals
Tests should cover growth behavior, NULL append cases, allocation failure handling by injected wrappers if possible, and expected exit status from `die()`.
