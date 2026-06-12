# Research: sources/llvm-project/clang-tools-extra/test/clang-move/move-used-helper-decls.cpp

## Purpose
This lit test verifies clang-move handling for move used helper decls. It builds a temporary project, invokes clang-move with old and new header/source paths, and checks the rewritten files.

## Important APIs/Data Structures
- Namespaces covered: a, b
- Key declarations: class HelperC1, class HelperC2, class HelperC3, class HelperC4, class Class1, class Class2, class Class3, class Class4, class Class5, class Class6, ... plus 1 more
- Callable/tested functions or methods: HelperFun1, HelperFun2, Class1::f, Class2::f, HelperFun3, Class5::f, Class3::f, Class4::f, HelperFun4, Class6::f, ... plus 10 more


## Control Flow
- Lit executes 39 RUN command(s): mkdir -p %t.dir/used-helper-decls; cp %S/Inputs/helper_decls_test*  %t.dir/used-helper-decls/; cd %t.dir/used-helper-decls; clang-move -names="a::Class1" -new_cc=%t.dir/used-helper-decls/new_helper_decls_test.cpp -new_header=%t.dir/used-helper-decls/new_helper_decls_test.h -old_cc=%t.dir/used-helper-decls/helper_decls_test.cpp -old_header=../used-helper-decls/helper_decls_test.h %t.dir/used-helper-decls/helper_decls_test.cpp -- -std=c++11; FileCheck -input-file=%t.dir/used-helper-decls/new_helper_decls_test.cpp -check-prefix=CHECK-NEW-CLASS1-CPP %s; ... plus 34 more
- FileCheck prefixes used: CHECK-NEW-CLASS1-CPP, CHECK-NEW-CLASS1-CPP-SAME, CHECK-NEW-CLASS1-CPP-NEXT, CHECK-OLD-CLASS1-CPP, CHECK-OLD-CLASS1-CPP-NOT, CHECK-NEW-CLASS2-CPP, CHECK-NEW-CLASS2-CPP-SAME, CHECK-NEW-CLASS2-CPP-NEXT, CHECK-OLD-CLASS2-CPP, CHECK-OLD-CLASS2-CPP-NOT, CHECK-OLD-CLASS2-CPP-NEXT, CHECK-NEW-CLASS3-CPP, ... plus 41 more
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
- FileCheck prefixes present: CHECK-NEW-CLASS1-CPP, CHECK-NEW-CLASS1-CPP-SAME, CHECK-NEW-CLASS1-CPP-NEXT, CHECK-OLD-CLASS1-CPP, CHECK-OLD-CLASS1-CPP-NOT, CHECK-NEW-CLASS2-CPP, CHECK-NEW-CLASS2-CPP-SAME, CHECK-NEW-CLASS2-CPP-NEXT, CHECK-OLD-CLASS2-CPP, CHECK-OLD-CLASS2-CPP-NOT, ... plus 43 more
- File size signal: 438 source line(s), useful for spotting accidental truncation in future edits.

