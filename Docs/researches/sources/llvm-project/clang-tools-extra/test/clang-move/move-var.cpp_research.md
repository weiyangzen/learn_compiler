# Research: sources/llvm-project/clang-tools-extra/test/clang-move/move-var.cpp

## Purpose
This lit test verifies clang-move handling for move var. It builds a temporary project, invokes clang-move with old and new header/source paths, and checks the rewritten files.

## Important APIs/Data Structures
- The file is primarily a lit driver or minimal source fixture; its API surface is the declarations and annotations embedded directly in the file.


## Control Flow
- Lit executes 16 RUN command(s): mkdir -p %t.dir/move-var; cp %S/Inputs/var_test*  %t.dir/move-var; cd %t.dir/move-var; clang-move -names="a::kGlobalInt" -new_header=%t.dir/move-var/new_var_test.h -old_header=../move-var/var_test.h -old_cc=../move-var/var_test.cpp -new_cc=%t.dir/move-var/new_var_test.cpp %t.dir/move-var/var_test.cpp --; FileCheck -input-file=%t.dir/move-var/var_test.h -check-prefix=CHECK-OLD-VAR-H-CASE1 %s; ... plus 11 more
- FileCheck prefixes used: CHECK-OLD-VAR-H-CASE1-NOT, CHECK-OLD-VAR-H-CASE1, CHECK-OLD-VAR-CPP-CASE1-NOT, CHECK-NEW-VAR-H-CASE1, CHECK-NEW-VAR-H-CASE1-NOT, CHECK-NEW-VAR-CPP-CASE1, CHECK-OLD-VAR-H-CASE2-NOT, CHECK-OLD-VAR-H-CASE2, CHECK-OLD-VAR-CPP-CASE2-NOT, CHECK-NEW-VAR-H-CASE2, CHECK-NEW-VAR-H-CASE2-NOT, CHECK-NEW-VAR-CPP-CASE2, ... plus 2 more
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
- FileCheck prefixes present: CHECK-OLD-VAR-H-CASE1-NOT, CHECK-OLD-VAR-H-CASE1, CHECK-OLD-VAR-CPP-CASE1-NOT, CHECK-NEW-VAR-H-CASE1, CHECK-NEW-VAR-H-CASE1-NOT, CHECK-NEW-VAR-CPP-CASE1, CHECK-OLD-VAR-H-CASE2-NOT, CHECK-OLD-VAR-H-CASE2, CHECK-OLD-VAR-CPP-CASE2-NOT, CHECK-NEW-VAR-H-CASE2, ... plus 4 more
- File size signal: 46 source line(s), useful for spotting accidental truncation in future edits.

