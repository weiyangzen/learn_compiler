# Research: sources/libabigail/tests/data/test-abidiff-exit/test-member-size-v1.cc

Source group: `group-004743-f44c3d40f8ee`
Grouped report: `Docs/researches/groups/group-004743-f44c3d40f8ee_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-member-size-v1.cc`
Purpose: changed version of the member-size fixture, adding `int y;` to `S` to force a concrete layout delta. The same symbols (`S`, `M`, `T`, `U`, `reg1`, `reg2`) are preserved so diffing isolates structure growth rather than symbol churn. Integration role is to verify that abidiff reports member-size changes not only on `S` but also on enclosing `T`/`U` if layout propagation is modeled correctly. Risk/study note: because `M` only points to `S`, it should not change size itself, which makes this a useful selective-propagation case.
