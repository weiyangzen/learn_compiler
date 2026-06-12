# Research: sources/linux/tools/testing/selftests/run_kselftest.sh

## Purpose
Runs installed kselftest collections from `kselftest-list.txt` with filtering, skipping, logging, dry-run, namespace, and timeout options.

## Important APIs/Data Structures
Important variables include `BASE_DIR`, `available`, `COLLECTIONS`, `TESTS`, `SKIP`, `dryrun`, `ERROR_ON_FAIL`, and optional per-test log variables. It sources `./kselftest/runner.sh` for `run_many` and KTAP helpers.

## Control Flow
The script parses CLI options, validates selected collections/tests against the available list, removes skipped tests, prints a KTAP plan, iterates each collection directory, invokes `run_many` for tests in that collection, returns to the base directory, prints totals, and exits pass or fail depending on accumulated failures and `--no-error-on-fail`.

## Dependencies
Depends on POSIX shell, `kselftest-list.txt`, `kselftest/runner.sh`, grep/sed/sort/wc/cut, writable log paths for logging modes, and optional `/dev/kmsg` write access.

## Integration Points
This is the installed-test entry point tying individual collection scripts and binaries to a single command-line runner.

## Risks
Filtering relies on exact `collection:test` string matches and simple grep patterns, so unusual names could affect selection. Summary and per-test logging are documented as conflicting but conflict enforcement is delegated or absent in this script.

## Test/Build Signals
Runtime output is KTAP. Exit is `KSFT_FAIL` if failures occurred and `ERROR_ON_FAIL` is true, otherwise `KSFT_PASS`.
