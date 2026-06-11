# Research: sources/libabigail/tests/data/test-read-common/PR26261/PR26261-objb.h

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-common/PR26261/PR26261-objb.h`
Purpose: declares the intentionally different function-pointer type on the `SB` side. `fn_ptr_type_b_t` has signature `(int,int,char)->void`, `struct SB` stores it in `m2`, and `fun_objb` exposes the type into the test corpus; study note is the visible mismatch with `SA`’s two-parameter typedefs.
