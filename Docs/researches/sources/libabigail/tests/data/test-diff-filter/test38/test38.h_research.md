# Research: sources/libabigail/tests/data/test-diff-filter/test38/test38.h

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-filter/test38/test38.h`
Public header for `test38`. It forward-declares `struct opaque_type`, defines `container_type` with `struct stub_type* s`, and declares `bar`/`baz`. Risk: `stub_type` is referenced but not declared here, so the package intentionally relies on private TU-local definitions to test filtering of opaque/internal details.
