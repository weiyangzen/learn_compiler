# Research: sources/llvm-project/clang-tools-extra/test/clang-query/errors.c

## Purpose
This lit test exercises clang-query command handling for errors. It checks matcher execution, script loading, parse errors, or invalid command-line paths through FileCheck assertions.

## Important APIs/Data Structures
- The file is primarily a lit driver or minimal source fixture; its API surface is the declarations and annotations embedded directly in the file.


## Control Flow
- Lit executes 5 RUN command(s): not clang-query -c foo -c bar %s -- | FileCheck %s; not clang-query -f %S/Inputs/foo.script %s -- | FileCheck %s; not clang-query -f %S/Inputs/nonexistent.script %s -- 2>&1 | FileCheck --check-prefix=CHECK-NONEXISTENT %s; not clang-query -c 'file %S/Inputs/nonexistent.script' %s -- 2>&1 | FileCheck --check-prefix=CHECK-NONEXISTENT-FILEQUERY %s; not clang-query -c foo -f foo %s -- 2>&1 | FileCheck --check-prefix=CHECK-BOTH %s
- FileCheck prefixes used: CHECK, CHECK-NOT, CHECK-NONEXISTENT, CHECK-NONEXISTENT-FILEQUERY, CHECK-BOTH
- The test flow is lit -> clang-query invocation -> generated output or diagnostics -> FileCheck comparison against inline expectations.


## Dependencies
- Test tools and shell helpers: not, clang-query, FileCheck
- Depends on sibling Inputs fixtures from the provided clang-tools-extra test subtree.


## Integration Points
- Integrated into the LLVM lit suite as a standalone clang-query test file.
- The RUN lines define the build/test contract and temporary-file layout.
- Inline CHECK annotations are the oracle for expected output, diagnostics, or rewritten source.


## Risks
- RUN-line substitutions and temporary paths are fragile if lit variables or tool output paths change.
- FileCheck expectations are order- and spelling-sensitive; formatter or diagnostic wording changes can break the test without changing semantics.


## Test/Build Signals
- Primary signal is successful execution of the inline RUN pipeline under llvm-lit.
- FileCheck prefixes present: CHECK, CHECK-NOT, CHECK-NONEXISTENT, CHECK-NONEXISTENT-FILEQUERY, CHECK-BOTH
- File size signal: 12 source line(s), useful for spotting accidental truncation in future edits.

