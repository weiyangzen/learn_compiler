# Research: sources/llvm-project/clang-tools-extra/test/clang-move/move-template-class.cpp

## Purpose
This lit test verifies clang-move handling for move template class. It builds a temporary project, invokes clang-move with old and new header/source paths, and checks the rewritten files.

## Important APIs/Data Structures
- Key declarations: class A, class B
- Callable/tested functions or methods: f, g, h, k, A<T>::f, A<T>::h, A<T>::g, A<T>::k, B::f


## Control Flow
- Lit executes 13 RUN command(s): mkdir -p %t.dir/move-template-class; cp %S/Inputs/template_class_test*  %t.dir/move-template-class; cd %t.dir/move-template-class; clang-move -names="A,B" -new_cc=%t.dir/move-template-class/new_template_class_test.cpp -new_header=%t.dir/move-template-class/new_template_class_test.h -old_cc=%t.dir/move-template-class/template_class_test.cpp -old_header=../move-template-class/template_class_test.h %t.dir/move-template-class/template_class_test.cpp --; FileCheck -input-file=%t.dir/move-template-class/template_class_test.cpp -check-prefix=CHECK-OLD-TEST-EMPTY -allow-empty %s; ... plus 8 more
- FileCheck prefixes used: CHECK-OLD-TEST-EMPTY, CHECK-NEW-TEST-H-CASE1, CHECK-NEW-TEST-CPP-CASE1, CHECK-OLD-TEST-H-CASE2, CHECK-OLD-TEST-CPP-CASE2, CHECK-NEW-TEST-H-CASE2, CHECK-NEW-TEST-CPP-CASE2
- The test flow is lit -> clang-move invocation -> generated output or diagnostics -> FileCheck comparison against inline expectations.


## Dependencies
- Test tools and shell helpers: mkdir, cp, clang-move, FileCheck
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
- FileCheck prefixes present: CHECK-OLD-TEST-EMPTY, CHECK-NEW-TEST-H-CASE1, CHECK-NEW-TEST-CPP-CASE1, CHECK-OLD-TEST-H-CASE2, CHECK-OLD-TEST-CPP-CASE2, CHECK-NEW-TEST-H-CASE2, CHECK-NEW-TEST-CPP-CASE2
- File size signal: 86 source line(s), useful for spotting accidental truncation in future edits.

