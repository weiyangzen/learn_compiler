# Research: sources/libabigail/tests/data/test-abidiff-exit/btf/test0-v0.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/btf/test0-v0.c`
Baseline BTF fixture defining enums, a union `u_type`, a struct `foo_type` with qualified pointers/arrays, function `fn0(const foo_type*)`, and global array `foos`. It is built with `-gbtf` to validate BTF-based ABI reading. Risk/study point: qualifiers, enum membership, and union member choices are all part of the intended diff surface.
