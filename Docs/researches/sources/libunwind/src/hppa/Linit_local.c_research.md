# Research: sources/libunwind/src/hppa/Linit_local.c

## Purpose
Instantiates local HPPA cursor initialization from `ucontext_t` for the local build configuration.

## Important APIs/Data Structures
Includes `<libunwind.h>` and `Ginit_local.c`, exposing `unw_init_local()` and `unw_init_local2()`.

## Control Flow
Runtime behavior is inherited from `Ginit_local.c`.

## Dependencies
Depends on `libunwind.h` and the included generic HPPA implementation.

## Integration Points
Provides the local build’s public entry points for starting HPPA unwinding from a captured context.

## Risks
Wrapper indirection only; semantic risk is inherited from `Ginit_local.c`.

## Test/Build Signals
Indirectly validated by local-context initialization tests.
