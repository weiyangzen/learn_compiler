# Research: sources/llvm-project/lldb/test/API/lang/cpp/nested-template/main.cpp

## Purpose
- C++ fixture source compiled as an inferior program or support translation unit for an LLDB API test.
- Exercises type/debug-info handling for `Outer`, `T`, `Inner`, `Struct`, `Union`.
- Contains the executable entry point that creates the runtime state inspected by LLDB.

## Important APIs and Data Structures
- Namespaces: `NS`.
- Types/classes: `Outer`, `T`, `Inner`, `Struct`, `Union`.
- Templates: `template <class T>`, `template <typename T>`.
- Functions/methods seen: `Outer`, `main`.
- Notable variables/data members detected: `Inner`, `NS`.

## Control Flow
- Runtime flow begins in `main`, constructs fixture objects/values, then reaches comments or statements targeted by debugger breakpoints.
- Template instantiation or specialization participates in the observable debug-info/type state.

## Dependencies
- Sibling listed files in this fixture: `TestNestedTemplate.py`, `Makefile`.

## Integration Points
- Compiled by the local Makefile/test harness and then debugged by the sibling Python LLDB API test.

## Risks
- The fixture targets nuanced C++ debug-info behavior; compiler, ABI, or DWARF emission changes can alter LLDB-visible types/values.

## Test and Build Signals
- Build success and the ability to stop in this source are the baseline signals.
- Debug info should expose the listed functions/types to LLDB commands or API queries.
