# Research: sources/llvm-project/clang-tools-extra/test/clang-include-fixer/exit_on_fatal.cpp

## Purpose
This lit test verifies clang-include-fixer behavior for exit on fatal. It drives the tool against a minimal translation unit and checks inserted includes, diagnostics, ranking, or argument-handling behavior.

## Important APIs/Data Structures
- Includes: #include "doesnotexist.h"


## Control Flow
- Lit executes 3 RUN command(s): sed -e 's#//.*$##' %s > %t.cpp; not clang-include-fixer -db=fixed -input='foo= "foo.h"' %t.cpp --; FileCheck %s -input-file=%t.cpp
- FileCheck prefixes used: CHECK-NOT, CHECK, CHECK-NEXT
- The test flow is lit -> clang-include-fixer invocation -> generated output or diagnostics -> FileCheck comparison against inline expectations.


## Dependencies
- Source-level include dependencies are explicit in the include list above.
- Test tools and shell helpers: sed, not, clang-include-fixer, FileCheck


## Integration Points
- Integrated into the LLVM lit suite as a standalone clang-include-fixer test file.
- The RUN lines define the build/test contract and temporary-file layout.
- Inline CHECK annotations are the oracle for expected output, diagnostics, or rewritten source.


## Risks
- RUN-line substitutions and temporary paths are fragile if lit variables or tool output paths change.
- FileCheck expectations are order- and spelling-sensitive; formatter or diagnostic wording changes can break the test without changing semantics.


## Test/Build Signals
- Primary signal is successful execution of the inline RUN pipeline under llvm-lit.
- FileCheck prefixes present: CHECK-NOT, CHECK, CHECK-NEXT
- File size signal: 10 source line(s), useful for spotting accidental truncation in future edits.

