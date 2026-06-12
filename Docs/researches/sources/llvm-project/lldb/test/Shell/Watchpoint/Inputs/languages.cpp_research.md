# Research: sources/llvm-project/lldb/test/Shell/Watchpoint/Inputs/languages.cpp

## Purpose
C++ watchpoint input fixture with globals and a simple local variable.

## Important APIs/Data Structures
Defines global `uint64_t` variables `g_foo`, `g_bar`, and `g_baz`, then `main` prints a local `val`.

## Control Flow
Parent watchpoint tests can set watchpoints on globals or locals and run through a predictable `main` that touches standard output.

## Dependencies
Includes `<cstdint>` and `<iostream>` but uses `printf`, so parent compilation likely also depends on C library declarations tolerated by the compiler setup.

## Integration Points
Feeds LLDB watchpoint tests that vary language/runtime handling while observing global variable addresses and types.

## Risks
Header/use mismatch around `printf` can be sensitive to compiler strictness. Globals must remain externally visible for debugger lookup.

## Test/Build Signals
No local RUN lines; parent watchpoint tests build and drive it.
