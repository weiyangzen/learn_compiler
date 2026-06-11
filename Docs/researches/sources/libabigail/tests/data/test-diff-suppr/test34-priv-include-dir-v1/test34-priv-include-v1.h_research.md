# Research: sources/libabigail/tests/data/test-diff-suppr/test34-priv-include-dir-v1/test34-priv-include-v1.h

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/test34-priv-include-dir-v1/test34-priv-include-v1.h`
Private header variant grows `priv` to `unsigned m0; char m1;` and updates inline helpers. Risk: private inline code and private struct both change.
