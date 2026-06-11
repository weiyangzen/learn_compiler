# Research: sources/libabigail/tests/data/test-abidiff-exit/test-headers-dirs/headers-a/header-a-v1.h

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-headers-dirs/headers-a/header-a-v1.h`
Header A v1 is textually identical to v0 in the prompt. Its role is to keep one side stable while header B and the C implementation change. Risk/study point: unchanged text does not mean unchanged effective ABI if depended-on typedef targets change in another header.
