# Research: sources/llvm-project/clang/lib/Tooling/Core/Replacement.cpp

Source group: `group-005007-e7a133de192e`
Grouped report: `Docs/researches/groups/group-005007-e7a133de192e_research.md`

## `sources/llvm-project/clang/lib/Tooling/Core/Replacement.cpp`
Implements the core refactoring edit model: `Replacement` for a single file edit and `Replacements` for ordered, conflict-checked edit sets. Key behaviors are source-location/range conversion (`setFromSourceLocation`, `setFromSourceRange`), application through `Rewriter`, conflict detection in `Replacements::add`, order-independence merging, canonicalization of adjacent edits, and offset projection via `getShiftedCodePosition`. It depends on Clang source management/lexing/rewriting and LLVM error/container utilities; higher-level tooling uses it to represent, merge, group, and apply edits safely across files or in-memory code. Main risks are subtle offset-space bugs, special treatment of `UINT_MAX` offset header insertions, assertions that assume non-overlap invariants already hold, and range sizing returning `-1` for cross-file ranges but still flowing through unsigned lengths.
