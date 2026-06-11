# Research: sources/libabigail/tests/data/test-diff-dwarf/test42-PR21296-clanggcc.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test42-PR21296-clanggcc.cc`
Large reduced testcase for clang/gcc DWARF differences around templates, tuple internals, forwarding, and move semantics. Important symbols are `STR`, the hand-rolled `std` utilities/templates, `tpl`, `my_forward_as_tuple`, hidden `call`, and exported `clang()`. Risk/study note: this is a compiler-debug-format compatibility regression fixture, so the template structure and reference-category machinery are the core signal.
