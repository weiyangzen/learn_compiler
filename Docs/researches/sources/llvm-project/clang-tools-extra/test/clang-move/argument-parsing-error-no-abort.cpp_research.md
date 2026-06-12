# Research: sources/llvm-project/clang-tools-extra/test/clang-move/argument-parsing-error-no-abort.cpp

## Purpose
This lit test verifies clang-move handling for argument parsing error no abort. It builds a temporary project, invokes clang-move with old and new header/source paths, and checks the rewritten files.

## Important APIs/Data Structures
- Callable/tested functions or methods: main


## Control Flow
- Lit executes 1 RUN command(s): not clang-move --nonsense %s -- 2>&1 | FileCheck %s
- FileCheck prefixes used: CHECK
- The test flow is lit -> clang-move invocation -> generated output or diagnostics -> FileCheck comparison against inline expectations.


## Dependencies
- Test tools and shell helpers: not, clang-move, FileCheck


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
- FileCheck prefixes present: CHECK
- File size signal: 4 source line(s), useful for spotting accidental truncation in future edits.

