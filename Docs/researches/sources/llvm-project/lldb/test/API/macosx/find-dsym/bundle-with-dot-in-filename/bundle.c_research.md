# Research: sources/llvm-project/lldb/test/API/macosx/find-dsym/bundle-with-dot-in-filename/bundle.c

## Purpose
Inferior or fixture source for dSYM discovery for bundles/frameworks. It creates the target-side symbols, state, memory layout, registers, crash, or bundle contents consumed by the corresponding LLDB API test.

## Important APIs/Data Structures
File size: 4 lines. C/C++/assembly-visible functions: foo.

## Control Flow
Runtime starts at `main` when present, initializes the fixture state, and either stops at source markers, calls helper functions, triggers a signal/crash, loads a library, or exits with a known value. Key functions in flow: foo. Notable source markers/comments: No named items were detected beyond the file-level contract..

## Dependencies
Darwin/macOS platform behavior; Darwin dSYM generation/loading.

## Integration Points
Same-directory listed companions: Makefile, TestBundleWithDotInFilename.py, main.c. It provides symbols, source markers, register/memory state, packaging inputs, or generated artifacts that the associated test driver consumes.

## Risks
the file is small, so the main risk is silent drift from companion test expectations.

## Test/Build Signals
compilation/link success through the local Makefile.
