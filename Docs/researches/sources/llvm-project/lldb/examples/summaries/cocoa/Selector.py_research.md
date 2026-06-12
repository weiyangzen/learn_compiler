# Research: sources/llvm-project/lldb/examples/summaries/cocoa/Selector.py

## Purpose
This script summarizes Objective-C selectors in LLDB by displaying the selector C string instead of a raw pointer.

## Important APIs and Data Structures
The public functions are `SEL_Summary` for selector values and `SELPointer_Summary` for selector pointers. Both operate directly on `SBValue` objects and use process memory reads through LLDB data APIs.

## Control Flow
`SEL_Summary` obtains the selector value as an address, reads the pointed-to C string from the inferior process, and returns a quoted selector name. `SELPointer_Summary` dereferences a pointer-like value and delegates to the selector summary logic.

## Dependencies
The script imports `lldb` and relies on `SBValue`, `SBProcess`, and error-aware memory/string extraction methods exposed through LLDB Python.

## Integration Points
It is intended to be registered as a type summary for `SEL` and pointer-to-`SEL` types in LLDB's Objective-C formatter category. Other Cocoa formatters can benefit indirectly because selectors become readable in nested displays.

## Risks
Selector values are raw process pointers. Invalid pointers, null selectors, or targets with inaccessible memory can produce empty or failed summaries. Pointer-size and address-space issues are delegated to LLDB but still affect results.

## Test/Build Signals
Smoke tests should import the script and inspect variables of type `SEL`, `SEL *`, null selector values, and selectors from live Objective-C frames. Python syntax validation is sufficient for build-time checking.
