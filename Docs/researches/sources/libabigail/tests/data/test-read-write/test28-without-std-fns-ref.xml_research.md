# Research: sources/libabigail/tests/data/test-read-write/test28-without-std-fns-ref.xml

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-write/test28-without-std-fns-ref.xml`
Purpose: reference XML corpus for a `libtest24-drop-fns.so` extraction where user functions remain but a large standard-library ABI surface is still present. Key user-facing symbols are `foo` and `bar`; the rest of the file shows how much transitive std/wchar/locale machinery can appear in an unsuppressed or partially suppressed corpus.
