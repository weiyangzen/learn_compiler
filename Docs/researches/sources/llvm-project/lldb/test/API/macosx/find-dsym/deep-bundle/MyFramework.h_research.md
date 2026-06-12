# Research: sources/llvm-project/lldb/test/API/macosx/find-dsym/deep-bundle/MyFramework.h

## Purpose
Header fixture for dSYM discovery for bundles/frameworks, declaring APIs used by out-of-scope companion sources in the same test directory.

## Important APIs/Data Structures
File size: 1 lines. The file is intentionally minimal and contributes one small symbol/declaration or packaging rule.

## Control Flow
The header participates at compile time by exposing declarations to companion implementation or main files in the same test scenario.

## Dependencies
Darwin/macOS platform behavior; Darwin dSYM generation/loading.

## Integration Points
Same-directory listed companions: Makefile. It provides symbols, source markers, register/memory state, packaging inputs, or generated artifacts that the associated test driver consumes.

## Risks
the file is small, so the main risk is silent drift from companion test expectations.

## Test/Build Signals
successful compile/link of companion framework or executable sources.
