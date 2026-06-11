# Research: sources/libabigail/tests/data/test-abidiff-exit/replace-dm-with-compatible-anon-dm-1-v1.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/replace-dm-with-compatible-anon-dm-1-v1.c`
Variant replaces `member` with an anonymous union containing both `replaced_member` and hidden substruct field `member`. Integration role is a compatibility heuristic test inspired by kernel kABI patterns. Study note: the visible legacy field survives behind an anonymous wrapper, so pure structural diffing may overreport.
