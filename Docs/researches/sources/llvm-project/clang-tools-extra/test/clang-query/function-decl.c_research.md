# Research: sources/llvm-project/clang-tools-extra/test/clang-query/function-decl.c

## Purpose
This lit test exercises clang-query command handling for function decl. It checks matcher execution, script loading, parse errors, or invalid command-line paths through FileCheck assertions.

## Important APIs/Data Structures
- Callable/tested functions or methods: foo


## Control Flow
- Lit executes 1 RUN command(s): clang-query -c "match functionDecl()" %s -- | FileCheck %s
- FileCheck prefixes used: CHECK
- The test flow is lit -> clang-query invocation -> generated output or diagnostics -> FileCheck comparison against inline expectations.


## Dependencies
- Test tools and shell helpers: clang-query, FileCheck


## Integration Points
- Integrated into the LLVM lit suite as a standalone clang-query test file.
- The RUN lines define the build/test contract and temporary-file layout.
- Inline CHECK annotations are the oracle for expected output, diagnostics, or rewritten source.


## Risks
- RUN-line substitutions and temporary paths are fragile if lit variables or tool output paths change.
- FileCheck expectations are order- and spelling-sensitive; formatter or diagnostic wording changes can break the test without changing semantics.


## Test/Build Signals
- Primary signal is successful execution of the inline RUN pipeline under llvm-lit.
- FileCheck prefixes present: CHECK
- File size signal: 4 source line(s), useful for spotting accidental truncation in future edits.

