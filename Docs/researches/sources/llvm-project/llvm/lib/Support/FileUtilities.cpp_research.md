# Research: sources/llvm-project/llvm/lib/Support/FileUtilities.cpp

Source group: `group-006387-4405701fe0bf`
Grouped report: `Docs/researches/groups/group-006387-4405701fe0bf_research.md`

## `sources/llvm-project/llvm/lib/Support/FileUtilities.cpp`
- Purpose/integration: misc filesystem helpers, notably tolerant file diffing and permission/date propagation.
- Key symbols/deps/risks/study notes: `DiffFilesWithTolerance()` mmaps both files, fast-paths byte equality, then backs up to numeric token boundaries and compares parsed floats with absolute/relative tolerances, including Fortran-style `D`/`d` exponents; `FilePermissionsApplier::create/apply()` snapshots input metadata and reapplies timestamps, ownership, and permissions to an output. Risks: numeric diff is text-oriented and heuristic, not a formal parser; permission logic differs on Windows and strips setuid/setgid bits when writing to a different output file.
