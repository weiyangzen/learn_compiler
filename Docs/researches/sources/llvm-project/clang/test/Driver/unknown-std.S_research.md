# Research: sources/llvm-project/clang/test/Driver/unknown-std.S

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/unknown-std.S`
Sanity check that preprocessing an assembly source with `-std=c++11` does not error. This implicitly documents that language-standard flags are tolerated/ignored for `.S` preprocessing paths rather than rejected.
