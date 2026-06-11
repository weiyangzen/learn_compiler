# Research: sources/libabigail/tests/data/test-abidiff-exit/test-decl-enum-v0.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-decl-enum-v0.c`
Baseline declaration/definition swap fixture: `embodied_enum` is forward-declared only, while `disembodied_enum` is defined with enumerator `X`; both appear behind pointers in `reg1`/`reg2`. Integration role is to test enum completeness changes through pointer types. Study note: pointerness prevents direct size use, so the completeness transition itself is the target.
