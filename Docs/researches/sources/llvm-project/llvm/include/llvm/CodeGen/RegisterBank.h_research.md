# Research: sources/llvm-project/llvm/include/llvm/CodeGen/RegisterBank.h

Source group: `group-006178-db9101afa833`
Grouped report: `Docs/researches/groups/group-006178-db9101afa833_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/RegisterBank.h`
Declares `RegisterBank`, the target-global-isel concept for grouping register classes into banks. Key API: `getID`, `getName`, `verify`, `covers`, equality, `dump`, and `print`; dependencies are mostly forward declarations plus `Compiler.h`. Integration role: immutable descriptor used by `RegisterBankInfo` and targets’ bank-selection logic. Risk/study note: actual behavior of `verify/covers/print` is ABI-exported and out-of-line, so correctness depends on target-populated `CoveredClasses` bitmasks.
