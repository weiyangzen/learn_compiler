# Research: sources/libabigail/tests/data/test-alt-dwarf-file/test0.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-alt-dwarf-file/test0.cc`
Second DSO source in the alternate-DWARF fixture. It defines global `S global_s`, `S::get_m2()`, `foo(S&)`, and `bar()`, and the header comments encode the crucial `dwz -m ...` plus build-id symlink workflow. Risk/study note: ABI interest is modest, but the debug packaging/build-id indirection is the whole test.
