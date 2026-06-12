# Research: sources/llvm-project/lldb/test/API/functionalities/limit-debug-info/main.cpp

## Purpose
- C/C++ fixture source for tests type completion and expression behavior when debug info is intentionally incomplete.
- It is part of the `limit-debug-info` scenario and is used only by the listed LLDB API fixture files.

## Important APIs/Data Structures
- Includes `onetwo.h`.
- Defines type `InheritsFromOne` used by debugger type lookup/expression tests.
- Defines type `InheritsFromTwo` used by debugger type lookup/expression tests.
- Defines type `OneAsMember` used by debugger type lookup/expression tests.
- Defines type `TwoAsMember` used by debugger type lookup/expression tests.
- Defines type `ShadowedOne` used by debugger type lookup/expression tests.
- Defines or declares function/symbol `get_one`.
- Defines or declares function/symbol `get_two`.
- Defines or declares function/symbol `main`.
- Uses literal `onetwo.h` as an observable runtime or loader/symbol value.

## Control Flow
- Program execution starts in `main`, where comments and calls create deterministic breakpoint, stepping, loader, memory, or module states.
- The control path is intentionally small so debugger behavior is dominated by symbols, debug info, and source locations.
- The code avoids broad application logic and exists primarily to create a debugger-observable state.

## Dependencies
- Includes `onetwo.h`.
- Depends on the paired Makefile/test harness in the same listed fixture area.
- Debugger-facing behavior depends on compiler-emitted symbols, sections, debug info, and source line tables.

## Integration Points
- Pairs with Python tests in `sources/llvm-project/lldb/test/API/functionalities/limit-debug-info` that launch, break, step, inspect memory, or query modules.
- Build output is consumed as `a.out`, shared libraries, stripped binaries, or object fixtures depending on the local Makefile.

## Risks
- Renaming functions, comments, string literals, globals, or classes can break LLDB breakpoints, expressions, and output checks.
- Compiler optimization, inlining, or debug-info changes can move source locations or alter symbol visibility.
- Tiny fixture files often encode exact expected debugger state, so apparently harmless cleanups can change the test contract.

## Test and Build Signals
- Compiled by the local LLDB test Makefile or default test-suite build rules.
- Breakpoint comments and symbol names in this source are test signals, not incidental documentation.
- Line count: 32; empty file: False.
