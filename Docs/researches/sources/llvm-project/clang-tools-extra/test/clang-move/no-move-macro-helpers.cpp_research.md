# Research: sources/llvm-project/clang-tools-extra/test/clang-move/no-move-macro-helpers.cpp

## Purpose
This lit test verifies clang-move handling for no move macro helpers. It builds a temporary project, invokes clang-move with old and new header/source paths, and checks the rewritten files.

## Important APIs/Data Structures
- Key declarations: class A
- Callable/tested functions or methods: f1


## Control Flow
- Lit executes 14 RUN command(s): mkdir -p %t.dir/no-move-macro-helper; cat %S/Inputs/macro_helper_test.h > %t.dir/no-move-macro-helper/macro_helper_test.h; cat %S/Inputs/macro_helper_test.cpp > %t.dir/no-move-macro-helper/macro_helper_test.cpp; cd %t.dir/no-move-macro-helper; clang-move -names="A" -new_cc=%t.dir/no-move-macro-helper/new_test.cpp -new_header=%t.dir/no-move-macro-helper/new_test.h -old_cc=%t.dir/no-move-macro-helper/macro_helper_test.cpp -old_header=%t.dir/no-move-macro-helper/macro_helper_test.h %t.dir/no-move-macro-helper/macro_helper_test.cpp -- -std=c++11; ... plus 9 more
- FileCheck prefixes used: CHECK-NEW-TEST-CASE1-H, CHECK-OLD-TEST-CASE1-H-NOT, CHECK-OLD-TEST-CASE1-CPP, CHECK-NEW-TEST-CASE1-CPP-NOT, CHECK-NEW-TEST-CASE2-H, CHECK-NEW-TEST-CASE2-H-NEXT, CHECK-NEW-TEST-CASE2-CPP, CHECK-EMPTY
- The test flow is lit -> clang-move invocation -> generated output or diagnostics -> FileCheck comparison against inline expectations.


## Dependencies
- Test tools and shell helpers: mkdir, cat, clang-move, FileCheck
- Depends on sibling Inputs fixtures from the provided clang-tools-extra test subtree.


## Integration Points
- Integrated into the LLVM lit suite as a standalone clang-move test file.
- The RUN lines define the build/test contract and temporary-file layout.
- Inline CHECK annotations are the oracle for expected output, diagnostics, or rewritten source.


## Risks
- RUN-line substitutions and temporary paths are fragile if lit variables or tool output paths change.
- FileCheck expectations are order- and spelling-sensitive; formatter or diagnostic wording changes can break the test without changing semantics.
- Macro expansion locations are an intentional edge case; edits can change source ranges observed by tooling.
- Move tests are sensitive to include guards, namespace closing comments, helper declarations, and compile database path substitution.


## Test/Build Signals
- Primary signal is successful execution of the inline RUN pipeline under llvm-lit.
- FileCheck prefixes present: CHECK-NEW-TEST-CASE1-H, CHECK-OLD-TEST-CASE1-H-NOT, CHECK-OLD-TEST-CASE1-CPP, CHECK-NEW-TEST-CASE1-CPP-NOT, CHECK-NEW-TEST-CASE2-H, CHECK-NEW-TEST-CASE2-H-NEXT, CHECK-NEW-TEST-CASE2-CPP, CHECK-EMPTY
- File size signal: 43 source line(s), useful for spotting accidental truncation in future edits.

