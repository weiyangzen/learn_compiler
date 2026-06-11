# Research: sources/libabigail/tests/data/test-abidiff-exit/btf/test0-v1.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/btf/test0-v1.c`
New BTF variant adds enum values, adds `char *m2` to `u_type`, changes `foo_type::m0` from `const int*` to `int*`, and changes `fn0` to `int fn0(foo_type*, int)`. Integration role is a multi-axis BTF diff case spanning type qualifiers, union growth, and function ABI. Risk: BTF consumers must not lose qualifier or enum detail.
