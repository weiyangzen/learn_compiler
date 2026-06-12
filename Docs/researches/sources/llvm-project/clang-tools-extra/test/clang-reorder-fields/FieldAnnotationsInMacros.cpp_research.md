# Research: sources/llvm-project/clang-tools-extra/test/clang-reorder-fields/FieldAnnotationsInMacros.cpp

## Purpose
This lit test verifies clang-reorder-fields rewriting for FieldAnnotationsInMacros. It gives a target record and requested field order, then checks the transformed declarations, constructors, initializers, or diagnostics.

## Important APIs/Data Structures
- Key declarations: class Foo
- Callable/tested functions or methods: GUARDED_BY
- Preprocessor fixtures: #define GUARDED_BY(x) __attribute__((guarded_by(x)))


## Control Flow
- Lit executes 1 RUN command(s): clang-reorder-fields -record-name Foo -fields-order y,x %s -- | FileCheck %s
- The test flow is lit -> clang-reorder-fields invocation -> generated output or diagnostics -> FileCheck comparison against inline expectations.


## Dependencies
- Test tools and shell helpers: clang-reorder-fields, FileCheck


## Integration Points
- Integrated into the LLVM lit suite as a standalone clang-reorder-fields test file.
- The RUN lines define the build/test contract and temporary-file layout.


## Risks
- RUN-line substitutions and temporary paths are fragile if lit variables or tool output paths change.
- Macro expansion locations are an intentional edge case; edits can change source ranges observed by tooling.
- Field-order rewriting is sensitive to initializers, comments, access specifiers, macros, and C vs C++ syntax in this file.


## Test/Build Signals
- Primary signal is successful execution of the inline RUN pipeline under llvm-lit.
- File size signal: 9 source line(s), useful for spotting accidental truncation in future edits.

