# Research: sources/libabigail/tests/data/test-read-common/PR26261/PR26261-main.c

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-common/PR26261/PR26261-main.c`
Purpose is stated in the comment: ensure multiple function-pointer DIEs canonicalize to the same function type in emitted abixml. Visible dependencies are `PR26261-obja.h` and `PR26261-objb.h`; `wrapped_call(void (*)(int,int), int, int)` is the focal symbol, and the call through `sa.m2` links header-declared function-pointer members into one reachable scenario.
