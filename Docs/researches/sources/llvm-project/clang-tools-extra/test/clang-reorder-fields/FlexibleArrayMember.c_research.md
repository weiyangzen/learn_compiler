# Research: sources/llvm-project/clang-tools-extra/test/clang-reorder-fields/FlexibleArrayMember.c

## Purpose
This lit test verifies clang-reorder-fields rewriting for FlexibleArrayMember. It gives a target record and requested field order, then checks the transformed declarations, constructors, initializers, or diagnostics.

## Important APIs/Data Structures
- Key declarations: struct Foo


## Control Flow
- Lit executes 2 RUN command(s): clang-reorder-fields -record-name Foo -fields-order z,y,x %s -- 2>&1 | FileCheck --check-prefix=CHECK-BAD %s; clang-reorder-fields -record-name Foo -fields-order y,x,z %s -- | FileCheck --check-prefix=CHECK-GOOD %s
- FileCheck prefixes used: CHECK-BAD
- The test flow is lit -> clang-reorder-fields invocation -> generated output or diagnostics -> FileCheck comparison against inline expectations.


## Dependencies
- Test tools and shell helpers: clang-reorder-fields, FileCheck


## Integration Points
- Integrated into the LLVM lit suite as a standalone clang-reorder-fields test file.
- The RUN lines define the build/test contract and temporary-file layout.
- Inline CHECK annotations are the oracle for expected output, diagnostics, or rewritten source.


## Risks
- RUN-line substitutions and temporary paths are fragile if lit variables or tool output paths change.
- FileCheck expectations are order- and spelling-sensitive; formatter or diagnostic wording changes can break the test without changing semantics.
- Field-order rewriting is sensitive to initializers, comments, access specifiers, macros, and C vs C++ syntax in this file.


## Test/Build Signals
- Primary signal is successful execution of the inline RUN pipeline under llvm-lit.
- FileCheck prefixes present: CHECK-BAD
- File size signal: 10 source line(s), useful for spotting accidental truncation in future edits.

