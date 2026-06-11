# Research: sources/libabigail/tests/data/test-diff-suppr/test4-local-suppr-v1.h

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/test4-local-suppr-v1.h`
Header variant adds public `unsigned oops` to `public_type` and `char j` to `a_not_private_type`. Risk: comments explicitly mark these as real ABI breaks that should not be suppressed.
