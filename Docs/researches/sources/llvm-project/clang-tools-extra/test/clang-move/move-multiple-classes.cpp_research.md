# Research: sources/llvm-project/clang-tools-extra/test/clang-move/move-multiple-classes.cpp

## Purpose
This lit test verifies clang-move handling for move multiple classes. It builds a temporary project, invokes clang-move with old and new header/source paths, and checks the rewritten files.

## Important APIs/Data Structures
- Namespaces covered: c, a, b
- Key declarations: class NoMove, // CHECK-OLD-TEST-CPP: using a::Move1;, // CHECK-OLD-TEST-CPP: using namespace a;, // CHECK-OLD-TEST-CPP: using A = a::Move1;, // CHECK-OLD-TEST-CPP: using T = a::Move1;, class Move1, class Move2, class Move3, class Move4, class EnclosingMove5, ... plus 7 more
- Callable/tested functions or methods: f, NoMove::f, Move1::f, Move2::f, Move3::f, Move4::f, EnclosingMove5::Nested::f


## Control Flow
- Lit executes 9 RUN command(s): mkdir -p %t.dir/move-multiple-classes; cp %S/Inputs/multiple_class_test*  %t.dir/move-multiple-classes/; cd %t.dir/move-multiple-classes; clang-move -names="c::EnclosingMove5::Nested" -new_cc=%t.dir/move-multiple-classes/new_multiple_class_test.cpp -new_header=%t.dir/move-multiple-classes/new_multiple_class_test.h -old_cc=%t.dir/move-multiple-classes/multiple_class_test.cpp -old_header=../move-multiple-classes/multiple_class_test.h -dump_result %t.dir/move-multiple-classes/multiple_class_test.cpp -- -std=c++11| FileCheck %s -check-prefix=CHECK-EMPTY; clang-move -names="a::Move1, b::Move2,c::Move3,c::Move4,c::EnclosingMove5" -new_cc=%t.dir/move-multiple-classes/new_multiple_class_test.cpp -new_header=%t.dir/move-multiple-classes/new_multiple_class_test.h -old_cc=%t.dir/move-multiple-classes/multiple_class_test.cpp -old_header=../move-multiple-classes/multiple_class_test.h %t.dir/move-multiple-classes/multiple_class_test.cpp -- -std=c++11; ... plus 4 more
- FileCheck prefixes used: CHECK-EMPTY, CHECK-OLD-TEST-H, CHECK-OLD-TEST-CPP, CHECK-NEW-TEST-H, CHECK-NEW-TEST-CPP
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
- FileCheck prefixes present: CHECK-EMPTY, CHECK-OLD-TEST-H, CHECK-OLD-TEST-CPP, CHECK-NEW-TEST-H, CHECK-NEW-TEST-CPP
- File size signal: 104 source line(s), useful for spotting accidental truncation in future edits.

