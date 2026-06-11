# Research: sources/libabigail/tests/data/test-abidiff-exit/test-rhbz2114909-v1.cc

Source group: `group-004743-f44c3d40f8ee`
Grouped report: `Docs/researches/groups/group-004743-f44c3d40f8ee_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-rhbz2114909-v1.cc`
Purpose: reduced-inheritance variant of the regression fixture, where `ns2::C` now inherits only from `ns1::base_2`. Symbols stay otherwise stable: `ns1::*`, `ns2::base_1`, `ns2::C`, and `foo(ns2::C&)`. Integration role is to exercise abidiff handling of drastic base-subobject changes without needing method overrides or virtual inheritance. Risk/study note: `ns2::base_1` remains defined but unused by `C`, which helps separate “type still exists” from “inheritance edge removed.”
