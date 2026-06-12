# Research: sources/llvm-project/clang-tools-extra/test/clang-reorder-fields/FieldDependencyWarningDerived.cpp

## Purpose
This lit test verifies clang-reorder-fields rewriting for FieldDependencyWarningDerived. It gives a target record and requested field order, then checks the transformed declarations, constructors, initializers, or diagnostics.

## Important APIs/Data Structures
- Namespaces covered: bar
- Key declarations: struct Base, class Derived, class fields
- Callable/tested functions or methods: Derived


## Control Flow
- Lit executes 1 RUN command(s): clang-reorder-fields -record-name bar::Derived -fields-order z,y %s -- 2>&1 | FileCheck --check-prefix=CHECK-MESSAGES %s
- FileCheck prefixes used: CHECK-MESSAGES, CHECK-MESSAGES-NOT
- The test flow is lit -> clang-reorder-fields invocation -> generated output or diagnostics -> FileCheck comparison against inline expectations.


## Dependencies
- Test tools and shell helpers: clang-reorder-fields, FileCheck


## Integration Points
- Integrated into the LLVM lit suite as a standalone clang-reorder-fields test file.
- The RUN lines define the build/test contract and temporary-file layout.
- Inline CHECK annotations are the oracle for expected output, diagnostics, or rewritten source.
- CHECK-MESSAGES lines connect this source to clang-tidy diagnostic validation.


## Risks
- RUN-line substitutions and temporary paths are fragile if lit variables or tool output paths change.
- FileCheck expectations are order- and spelling-sensitive; formatter or diagnostic wording changes can break the test without changing semantics.
- Line-relative checks make edits near declarations or diagnostics risky unless offsets are updated together.
- Field-order rewriting is sensitive to initializers, comments, access specifiers, macros, and C vs C++ syntax in this file.


## Test/Build Signals
- Primary signal is successful execution of the inline RUN pipeline under llvm-lit.
- FileCheck prefixes present: CHECK-MESSAGES, CHECK-MESSAGES-NOT
- File size signal: 36 source line(s), useful for spotting accidental truncation in future edits.

