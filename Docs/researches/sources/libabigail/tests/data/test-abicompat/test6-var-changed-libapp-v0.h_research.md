# Research: sources/libabigail/tests/data/test-abicompat/test6-var-changed-libapp-v0.h

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test6-var-changed-libapp-v0.h`
Baseline header defining `S0`, `S1`, and `extern S0* bar; extern S1* foo;`. It establishes both data-symbol types and pointee layouts. Risk/study point: changing `S0`/`S1` without changing the globals’ declarations is still ABI-relevant.
