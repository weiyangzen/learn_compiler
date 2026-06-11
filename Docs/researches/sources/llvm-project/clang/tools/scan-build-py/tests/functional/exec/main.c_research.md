# Research: sources/llvm-project/clang/tools/scan-build-py/tests/functional/exec/main.c

Source group: `group-006103-8b82071a654b`
Grouped report: `Docs/researches/groups/group-006103-8b82071a654b_research.md`

## `sources/llvm-project/clang/tools/scan-build-py/tests/functional/exec/main.c`
Fixture program that spawns `/usr/bin/cc` through many exec/spawn variants and writes expected compilation-database JSON alongside created source files. Important pieces are environment access portability (`get_environ`), expected-output helpers, `FORK` macro, one `call_*` function per process API, and `wait_for`. It integrates with `test_exec_anatomy.py` by producing the golden JSON for interception comparison. Risks: hardcoded compiler paths (`/usr/bin/cc`), hand-written JSON emission, and global mutable state make it intentionally fixture-like rather than robust production C.
