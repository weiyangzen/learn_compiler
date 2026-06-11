# Research: sources/libabigail/tests/data/test-abidiff-exit/test-leaf-stats-v1.cc

Source group: `group-004743-f44c3d40f8ee`
Grouped report: `Docs/researches/groups/group-004743-f44c3d40f8ee_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-leaf-stats-v1.cc`
Purpose: minimal ABI fixture for `--leaf-changes-only` accounting, specifically to ensure one variable and one function signature change are counted. Important symbols are `changed_var` and `changed_fun()`, both widened to `long`, with comments documenting the baseline as `int`. It has no local dependencies beyond the C++ front end and pairs with an unseen older object version in the same test family. Risk/study note: the test intent lives mostly in comments and type width assumptions, so host ABI differences or comment drift would make failures harder to interpret.
