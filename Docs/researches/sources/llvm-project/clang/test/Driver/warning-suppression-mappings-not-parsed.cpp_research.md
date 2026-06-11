# Research: sources/llvm-project/clang/test/Driver/warning-suppression-mappings-not-parsed.cpp

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/warning-suppression-mappings-not-parsed.cpp`
Checks `-fdriver-only --warning-suppression-mappings=` does not parse warning names early enough to emit unknown-warning diagnostics. Integration role is separation of driver-only behavior from full frontend parsing.
