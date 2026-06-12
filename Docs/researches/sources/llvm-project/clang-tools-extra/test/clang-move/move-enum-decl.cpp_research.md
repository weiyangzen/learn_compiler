# Research: sources/llvm-project/clang-tools-extra/test/clang-move/move-enum-decl.cpp

## Purpose
This lit test verifies clang-move handling for move enum decl. It builds a temporary project, invokes clang-move with old and new header/source paths, and checks the rewritten files.

## Important APIs/Data Structures
- Namespaces covered: a
- Key declarations: enum declarations, enum E1, enum E2


## Control Flow
- Lit executes 12 RUN command(s): mkdir -p %t.dir/move-enum; cp %S/Inputs/enum.h  %t.dir/move-enum/enum.h; echo '#include "enum.h"' > %t.dir/move-enum/enum.cpp; cd %t.dir/move-enum; clang-move -names="a::E1" -new_cc=%t.dir/move-enum/new_test.cpp -new_header=%t.dir/move-enum/new_test.h -old_cc=%t.dir/move-enum/enum.cpp -old_header=%t.dir/move-enum/enum.h %t.dir/move-enum/enum.cpp -- -std=c++11; ... plus 7 more
- FileCheck prefixes used: CHECK-NEW-TEST-H-CASE1, CHECK-NEW-TEST-H-CASE1-NEXT, CHECK-OLD-TEST-H-CASE1-NOT, CHECK-NEW-TEST-H-CASE2, CHECK-NEW-TEST-H-CASE2-NEXT, CHECK-OLD-TEST-H-CASE2-NOT, CHECK-EMPTY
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
- FileCheck prefixes present: CHECK-NEW-TEST-H-CASE1, CHECK-NEW-TEST-H-CASE1-NEXT, CHECK-OLD-TEST-H-CASE1-NOT, CHECK-NEW-TEST-H-CASE2, CHECK-NEW-TEST-H-CASE2-NEXT, CHECK-OLD-TEST-H-CASE2-NOT, CHECK-EMPTY
- File size signal: 44 source line(s), useful for spotting accidental truncation in future edits.

