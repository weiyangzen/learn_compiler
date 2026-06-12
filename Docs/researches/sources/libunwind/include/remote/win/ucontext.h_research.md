# Research: sources/libunwind/include/remote/win/ucontext.h

## Purpose
Acts as a thin compatibility forwarding header so sources including `<ucontext.h>` in MSVC builds resolve to the shimmed `<sys/ucontext.h>` definition.

## Important APIs/Data Structures
- Includes `<sys/ucontext.h>` and defines nothing else.

## Control Flow
No runtime logic. Compile-time behavior is limited to `_MSC_VER`-guarded inclusion forwarding.

## Dependencies
- Depends entirely on `remote/win/sys/ucontext.h`.

## Integration Points
- Lets shared libunwind code keep Unix-style include names while using the Windows compatibility tree.

## Risks
- Any deficiencies in `sys/ucontext.h` propagate directly here.
- Because it adds no extra guarantees, callers may overestimate how complete the resulting `ucontext_t` model is.

## Test/Build Signals
- Build signal: source files including `<ucontext.h>` compile under MSVC with the compatibility include path configured.
