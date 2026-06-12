# Research: sources/llvm-project/clang-tools-extra/test/clang-move/move-type-alias.cpp

## Purpose
This lit test verifies clang-move handling for move type alias. It builds a temporary project, invokes clang-move with old and new header/source paths, and checks the rewritten files.

## Important APIs/Data Structures
- Key declarations: // CHECK-NEW-TEST-H-CASE1: typedef int Int1;, // CHECK-OLD-TEST-H-CASE1-NOT: typedef int Int1;, // CHECK-NEW-TEST-H-CASE2: using Int2 = int;, // CHECK-OLD-TEST-H-CASE2-NOT: using Int2 = int;, class T, // CHECK-NEW-TEST-H-CASE3: template<class T> using B = A<T>;, // CHECK-OLD-TEST-H-CASE3-NOT: template<class T> using B = A<T>;


## Control Flow
- Lit executes 14 RUN command(s): mkdir -p %t.dir/move-type-alias; cp %S/Inputs/type_alias.h  %t.dir/move-type-alias/type_alias.h; echo '#include "type_alias.h"' > %t.dir/move-type-alias/type_alias.cpp; cd %t.dir/move-type-alias; clang-move -names="Int1" -new_cc=%t.dir/move-type-alias/new_test.cpp -new_header=%t.dir/move-type-alias/new_test.h -old_cc=%t.dir/move-type-alias/type_alias.cpp -old_header=%t.dir/move-type-alias/type_alias.h %t.dir/move-type-alias/type_alias.cpp -- -std=c++11; ... plus 9 more
- FileCheck prefixes used: CHECK-NEW-TEST-H-CASE1, CHECK-OLD-TEST-H-CASE1-NOT, CHECK-NEW-TEST-H-CASE2, CHECK-OLD-TEST-H-CASE2-NOT, CHECK-NEW-TEST-H-CASE3, CHECK-OLD-TEST-H-CASE3-NOT, CHECK-EMPTY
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
- FileCheck prefixes present: CHECK-NEW-TEST-H-CASE1, CHECK-OLD-TEST-H-CASE1-NOT, CHECK-NEW-TEST-H-CASE2, CHECK-OLD-TEST-H-CASE2-NOT, CHECK-NEW-TEST-H-CASE3, CHECK-OLD-TEST-H-CASE3-NOT, CHECK-EMPTY
- File size signal: 52 source line(s), useful for spotting accidental truncation in future edits.

