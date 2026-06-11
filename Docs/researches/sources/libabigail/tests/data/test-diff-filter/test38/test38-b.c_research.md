# Research: sources/libabigail/tests/data/test-diff-filter/test38/test38-b.c

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-filter/test38/test38-b.c`
One implementation unit in `test38`. It privately defines `struct stub_type { unsigned int m0; char m2; }` and exports `bar(struct container_type*)`; since `stub_type` is not in the public header, it is internal noise. Risk/study note: object ordering may surface or hide this private type.
