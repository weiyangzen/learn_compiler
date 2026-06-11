# Research: sources/libabigail/tests/data/test-abicompat/test5-fn-changed-libapp-v1.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test5-fn-changed-libapp-v1.cc`
New provider flips the layouts: `S0` gains `char m1`, `S1` loses `m1`, while `bar`/`foo` signatures stay textually stable. Integration role is to test whether ABI tooling catches type changes behind unchanged symbol names. Risk: source compatibility is weaker than binary compatibility here because callers may embed these structs.
