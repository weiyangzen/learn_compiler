# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/packed-alignof.cpp

## Purpose

This XFAILed C++ LLDB expression test documents expected alignment and size computation for packed base classes and derived classes. It focuses on how DWARF and LLDB expression evaluation represent `__attribute__((packed))` in C++ layout.

## Important APIs/Data Structures

The data structures are `packed` with `int`, `char`, and `int` members, `foo`, `base : foo`, `packed_base`, and `derived : packed, packed_base` with an `alignas(2)` member. The test APIs are `%clangxx_host -gdwarf`, LLDB `expr alignof(...)`, `expr sizeof(...)`, and FileCheck.

## Control Flow

The test builds the program, launches LLDB, evaluates `alignof(base)`, `alignof(packed_base)`, `alignof(derived)`, and `sizeof(derived)`, then checks expected values 4, 1, 2, and 16. The source has no runtime behavior beyond an empty `main`; all behavior is in debug type import and expression evaluation.

## Dependencies

It depends on Clang's DWARF emission for packed and aligned C++ records, LLDB's Clang expression parser, and FileCheck. `XFAIL: *` marks the expectations as currently not passing or not reliably supported.

## Integration Points

This integrates with LLDB's imported Clang AST record layout and expression evaluator. It complements `packed.cpp`, with a specific focus on `alignof` and derived layout involving an explicitly aligned field.

## Risks

The risk is mismatch between compiler layout and LLDB's reconstructed layout, which can make expressions report wrong `alignof` or `sizeof` values and corrupt variable display for packed types. The XFAIL status means this is currently a known risk area rather than enforced behavior.

## Test and Build Signals

Build signals are successful DWARF C++ compilation and LLDB expression execution. The documented desired test signal is FileCheck seeing `alignof(base)=4`, `alignof(packed_base)=1`, `alignof(derived)=2`, and `sizeof(derived)=16`.
