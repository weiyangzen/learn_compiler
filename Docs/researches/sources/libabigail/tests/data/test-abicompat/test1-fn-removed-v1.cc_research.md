# Research: sources/libabigail/tests/data/test-abicompat/test1-fn-removed-v1.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test1-fn-removed-v1.cc`
New library exporting only `fun1`. Integration role is the incompatible counterpart for the app that still needs `fun2`. Risk is straightforward unresolved-symbol breakage; compile comments also show this fixture is intentionally minimal and not focused on runtime behavior.
