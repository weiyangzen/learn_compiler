# Research: sources/libabigail/tests/data/test-abidiff-exit/test-rhbz2114909-v0.cc

Source group: `group-004743-f44c3d40f8ee`
Grouped report: `Docs/researches/groups/group-004743-f44c3d40f8ee_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-rhbz2114909-v0.cc`
Purpose: baseline for a multiple-inheritance layout/regression case tied to a specific bug (`rhbz2114909`). `ns2::C` inherits from three bases (`ns2::base_1`, `ns1::base_1`, `ns1::base_2`), has data members `m0` and `m1`, and is referenced by `foo(ns2::C&)`. Dependencies are C++ object layout and base-subobject ordering rules. Study note: this setup is sensitive to base-class count and order, so later inheritance pruning should create a clear ABI shape change even with unchanged members.
