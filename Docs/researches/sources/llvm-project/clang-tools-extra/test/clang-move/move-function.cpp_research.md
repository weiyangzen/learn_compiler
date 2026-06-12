# Research: sources/llvm-project/clang-tools-extra/test/clang-move/move-function.cpp

## Purpose
This lit test verifies clang-move handling for move function. It builds a temporary project, invokes clang-move with old and new header/source paths, and checks the rewritten files.

## Important APIs/Data Structures
- Key declarations: class A
- Callable/tested functions or methods: g, h, f, A::f


## Control Flow
- Lit executes 16 RUN command(s): mkdir -p %t.dir/move-function; cat %S/Inputs/function_test.h > %t.dir/move-function/function_test.h; cat %S/Inputs/function_test.cpp > %t.dir/move-function/function_test.cpp; cd %t.dir/move-function; clang-move -names="g" -new_header=%t.dir/move-function/new_function_test.h -old_header=../move-function/function_test.h %t.dir/move-function/function_test.cpp --; ... plus 11 more
- FileCheck prefixes used: CHECK-NEW-TEST-H-CASE1, CHECK-NEW-TEST-H-CASE2, CHECK-NEW-TEST-H-CASE3, CHECK-NEW-TEST-CPP-CASE3, CHECK-EMPTY, CHECK-NEW-TEST-H-CASE4, CHECK-NEW-TEST-CPP-CASE4
- The test flow is lit -> clang-move invocation -> generated output or diagnostics -> FileCheck comparison against inline expectations.


## Dependencies
- Test tools and shell helpers: mkdir, cat, clang-move, FileCheck, cp
- Depends on sibling Inputs fixtures from the provided clang-tools-extra test subtree.


## Integration Points
- Integrated into the LLVM lit suite as a standalone clang-move test file.
- The RUN lines define the build/test contract and temporary-file layout.
- Inline CHECK annotations are the oracle for expected output, diagnostics, or rewritten source.


## Risks
- RUN-line substitutions and temporary paths are fragile if lit variables or tool output paths change.
- FileCheck expectations are order- and spelling-sensitive; formatter or diagnostic wording changes can break the test without changing semantics.
- Move tests are sensitive to include guards, namespace closing comments, helper declarations, and compile database path substitution.


## Test/Build Signals
- Primary signal is successful execution of the inline RUN pipeline under llvm-lit.
- FileCheck prefixes present: CHECK-NEW-TEST-H-CASE1, CHECK-NEW-TEST-H-CASE2, CHECK-NEW-TEST-H-CASE3, CHECK-NEW-TEST-CPP-CASE3, CHECK-EMPTY, CHECK-NEW-TEST-H-CASE4, CHECK-NEW-TEST-CPP-CASE4
- File size signal: 70 source line(s), useful for spotting accidental truncation in future edits.

