# Research: sources/llvm-project/lldb/source/Host/macosx/cfcpp/CFCReleaser.h

## Purpose
Defines the generic RAII ownership primitive used by LLDB's CoreFoundation C++ wrappers.

## Important APIs/Data Structures
- `template <class T> class CFCReleaser` stores a CoreFoundation reference of type `T`.
- Constructors, destructor, copy construction, assignment, `reset`, `get`, conversion operators, and ownership helpers centralize retain/release behavior.
- The class asserts or guards around CoreFoundation reference management invariants.

## Control Flow
Construction stores or retains references according to the wrapper semantics. Destruction releases the held object when non-null. Assignment releases the old value and retains/adopts the new value as appropriate. Accessors expose the raw reference for CoreFoundation calls.

## Dependencies
Depends on `<CoreFoundation/CoreFoundation.h>` and `<cassert>`.

## Integration Points
All `CFC*` wrappers in this directory inherit from `CFCReleaser`. macOS host code relies on it to make CoreFoundation usage exception-safe and leak-resistant in C++/Objective-C++ code.

## Risks
Correctness depends on matching the wrapper's ownership convention to CoreFoundation Create/Get rules. Exposing raw references can still lead to over-release or leaks if callers manually manage them incorrectly.

## Test/Build Signals
Tests should verify retain/release balancing with owned and borrowed CF objects, copy/assignment behavior, reset behavior, and null handling. Static analysis for CoreFoundation ownership is valuable.
