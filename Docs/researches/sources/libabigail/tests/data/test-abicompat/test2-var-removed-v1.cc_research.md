# Research: sources/libabigail/tests/data/test-abicompat/test2-var-removed-v1.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test2-var-removed-v1.cc`
New provider retaining only `global_var0` and `global_var3`; `global_var1` and `global_var2` disappear. This directly breaks the app’s imported variable. Risk is hard compatibility failure even though some global surface remains.
