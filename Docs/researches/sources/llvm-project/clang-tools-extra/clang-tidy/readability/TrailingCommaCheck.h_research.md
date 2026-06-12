# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/TrailingCommaCheck.h

## Purpose
Declares the check that enforces trailing comma policy for enums and initializer lists.

## Important APIs/Data Structures
`TrailingCommaCheck` derives from `ClangTidyCheck`, supports C++ or C99, requests `TK_IgnoreUnlessSpelledInSource`, and defines `CommaPolicyKind`. It stores single-line and multi-line policies and declares private checking helpers.

## Control Flow
Constructor reads policy options. Implementation matches enum/init-list nodes, chooses policy by line count, and emits append/remove diagnostics.

## Dependencies
Depends on `../ClangTidyCheck.h`.

## Integration Points
Implemented by `TrailingCommaCheck.cpp` and registered as `readability-trailing-comma`.

## Risks
Policy enum mapping is defined in the `.cpp`; any new enum value must update that mapping.

## Test/Build Signals
Build verifies enum option mapping and language gate. Runtime tests should cover all policies.
