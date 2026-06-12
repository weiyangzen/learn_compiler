# Research: sources/llvm-project/clang-tools-extra/test/clang-move/move-class.cpp

## Purpose
This lit test verifies clang-move handling for move class. It builds a temporary project, invokes clang-move with old and new header/source paths, and checks the rewritten files.

## Important APIs/Data Structures
- Namespaces covered: a
- Key declarations: class Foo
- Callable/tested functions or methods: f, f2, Foo::f, Foo::f2


## Control Flow
- Lit executes 14 RUN command(s): mkdir -p %t.dir/clang-move/build; mkdir -p %t.dir/clang-move/include; mkdir -p %t.dir/clang-move/src; sed 's|$test_dir|%/t.dir/clang-move|g' %S/Inputs/database_template.json > %t.dir/clang-move/compile_commands.json; cp %S/Inputs/test.h  %t.dir/clang-move/include; ... plus 9 more
- FileCheck prefixes used: CHECK-NEW-TEST-H, CHECK-NEW-TEST-CPP, CHECK-OLD-TEST-EMPTY
- The test flow is lit -> clang-move invocation -> generated output or diagnostics -> FileCheck comparison against inline expectations.


## Dependencies
- Test tools and shell helpers: mkdir, clang-move, sed, cp, touch, FileCheck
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
- FileCheck prefixes present: CHECK-NEW-TEST-H, CHECK-NEW-TEST-CPP, CHECK-OLD-TEST-EMPTY
- File size signal: 43 source line(s), useful for spotting accidental truncation in future edits.

