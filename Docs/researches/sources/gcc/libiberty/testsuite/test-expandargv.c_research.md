# Research: sources/gcc/libiberty/testsuite/test-expandargv.c

## Purpose
Validates libiberty's argument-file expansion helpers by checking both `expandargv` and `buildargv` against a table of tricky quoting, whitespace, and embedded-NUL scenarios.

## Important APIs/Data Structures
Important routines are `fatal_error`, `hook_char_replace`, `run_replaces`, `writeout_test`, `erase_test`, `compare_argv`, `test_buildargv`, `run_tests`, and `main`. The embedded `test_data[]` array is the main data structure; it stores test file contents plus the expected argv vectors before and after expansion.

## Control Flow
`run_tests` walks the packed `test_data[]` table. For each test it writes a temporary `.lst` file, duplicates the expected argv arrays, converts the placeholder `\b` marker into real NUL bytes where required, optionally runs a direct `buildargv` check when the scenario maps cleanly to that API, then invokes `expandargv` and compares the resulting argv vector to the expected one. Temporary files are deleted after every case.

## Dependencies
Includes `config.h`, `libiberty.h`, stdio/errno/stdlib/string/unistd headers, and uses libiberty routines such as `buildargv`, `expandargv`, `dupargv`, `freeargv`, and `xstrerror`.

## Integration Points
The testsuite Makefile builds and runs this binary in `check-expandargv`. It specifically exercises two related parsing interfaces with a shared corpus.

## Risks
The harness uses predictable file names like `test-expandargv-%d.lst`, so concurrent runs in the same directory could collide. The placeholder-character replacement scheme is clever but subtle. Coverage is focused on quoted/escaped tokenization rather than pathological file-system failures.

## Test/Build Signals
`testsuite/Makefile.in` wires this program into `really-check`. Runtime output prints explicit `PASS`, `FAIL`, or `SKIP` lines per scenario.
