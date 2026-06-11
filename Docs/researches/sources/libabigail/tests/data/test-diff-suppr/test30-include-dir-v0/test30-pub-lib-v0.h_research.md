# Research: sources/libabigail/tests/data/test-diff-suppr/test30-include-dir-v0/test30-pub-lib-v0.h

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/test30-include-dir-v0/test30-pub-lib-v0.h`
Public header for the test30 public/private split. `class S` hides nested `priv_type* priv`, and friend/public `public_function(S*)` is the only exported operation. Integration role: keep private implementation behind a stable public header.
