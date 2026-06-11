# Research: sources/libabigail/tests/runtestslowselfcompare.sh.in

Source group: `group-004747-91b70f5493ff`
Grouped report: `Docs/researches/groups/group-004747-91b70f5493ff_research.md`

## `sources/libabigail/tests/runtestslowselfcompare.sh.in`
- Purpose: optional slow self-check that runs `abidw --abidiff` on `libabigail.so` against its own generated ABI XML.
- Important symbols/config: gated by `ENABLE_SLOW_TEST`; target is `@top_builddir@/src/.libs/libabigail.so`.
- Dependencies: built `abidw`.
- Integration role: expensive whole-library consistency check, likely excluded from default fast test passes.
- Risks: no explicit failure message beyond shell `-x`; backtick command substitution is unnecessary and obscures status handling.
- Study notes: this is a broad regression net for serializer/deserializer equivalence on libabigail itself.
