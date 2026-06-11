# Research: sources/llvm-project/clang/utils/TestUtils/pch-test.pl

Source group: `group-006136-80b24c39da24`
Grouped report: `Docs/researches/groups/group-006136-80b24c39da24_research.md`

## `sources/llvm-project/clang/utils/TestUtils/pch-test.pl`
Purpose: brute-force precompiled-header smoke tester for Clang test files.

Important symbols/configuration:
- `testfiles($suffix, $language)` scans `test/*/*.$suffix`, syntax-checks each file, emits a PCH with `clang -cc1 -emit-pch`, then reloads it with `-include-pch -ast-dump`.
- Tracks `passed`, `failed`, `skipped`; skipped means the source was not directly compilable.
- Handles SIGINT specially via `POSIX::SIGINT`.

Dependencies/integration:
- Assumes execution from the Clang source directory and `clang` available in `PATH`.
- Works directly against the test tree and generated `.pch` side files.

Risks:
- Uses backticked `ls test/*/*.$suffix`, so it is shell-dependent and brittle for unusual filenames.
- Hardcodes the older `test/*/*` layout and direct `clang -cc1` invocation.
- Writes temporary `.pch` next to test sources.

Study notes:
- This is a coarse regression aid, not lit-integrated test logic.
- Useful for understanding legacy PCH validation workflows around direct `-cc1` use.
