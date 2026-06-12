# Research: sources/linux/tools/testing/selftests/kselftest_deps.sh

## Purpose

`kselftest_deps.sh` checks build-system library dependencies for kselftests by parsing selftest Makefiles for `LDLIBS` patterns and attempting small compile/link tests.

## Important APIs and Data Structures

- `usage()` documents dependency-check invocation.
- `main()` validates it is run from the selftests top level, parses `-p`, creates temporary source/pass/fail files, discovers target Makefiles, and dispatches checks.
- Discovery helpers include `all_tests()`, `l1_test()`, `l2_test()`, `l3_test()`, `l4_test()`, and `l5_test()` for progressively more complex `LDLIBS` forms.
- `check_libs()` compiles/links a generated C file with each discovered library set.
- `print_results()` reports passed and failed dependency checks.

## Control Flow

The script starts in `main()`, ensures the current directory is `selftests`, decides whether to check all targets or one target/test pair, builds lists of tests with static, target-specific, pkg-config fallback, shell fallback, or extra-library `LDLIBS`, then calls level-specific parsers. Each parser extracts library flags and calls `check_libs()`, which records success/failure. Results are printed before exiting with the checker status.

## Dependencies

It depends on bash, makefile text conventions in selftests, `grep`, `awk`, `sed`, `mktemp`, `cc`/`gcc` through `CC`, and host development libraries referenced by selftest `LDLIBS`.

## Integration Points

The script is a developer/CI aid for the kselftest tree rather than a runtime test. It scans selftest Makefiles and helps identify missing host packages needed to build selected tests.

## Risks

The parser is intentionally text-based and can miss or misinterpret complex make logic. It filters selected variable patterns and shell substitutions, so new Makefile styles may need another parsing level. Running from the wrong directory is rejected.

## Test and Build Signals

Signals are a dependency report showing which library link checks pass or fail, plus a nonzero exit when required libraries are missing. A clean report improves confidence that host packages are available before building kselftests.
