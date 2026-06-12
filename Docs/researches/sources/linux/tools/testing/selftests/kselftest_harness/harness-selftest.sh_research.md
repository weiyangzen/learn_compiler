# Research: sources/linux/tools/testing/selftests/kselftest_harness/harness-selftest.sh

## Purpose
This shell wrapper converts the intentionally nonzero `harness-selftest` run into a stable pass/fail check by comparing its captured output against a golden file.

## Important APIs/data structures
The script uses `set -e`, computes `DIR="$(dirname $(readlink -f "$0"))"`, runs `"$DIR"/harness-selftest > harness-selftest.seen || true`, and then invokes `diff -u "$DIR"/harness-selftest.expected harness-selftest.seen`.

## Control flow
It resolves its own directory, executes the C binary while ignoring its exit status, writes stdout to `harness-selftest.seen`, and fails only if the unified diff differs from the expected transcript.

## Dependencies
The script depends on `/bin/sh`, `readlink -f`, `dirname`, `diff`, the compiled `harness-selftest` binary, and `harness-selftest.expected`. It assumes it can write `harness-selftest.seen` in the current working directory.

## Integration points
The local Makefile lists it as `TEST_PROGS`, so selftests execute this script. It pairs with `TEST_FILES := harness-selftest.expected` and `EXTRA_CLEAN := harness-selftest.seen`.

## Risks
The `.seen` file is written relative to the caller’s working directory, while the expected file is resolved from the script directory. Environments without GNU-style `readlink -f` can fail path resolution. Any harmless formatting change in the harness still fails the diff until the expected fixture is updated.

## Test/build signals
The only pass signal is `diff -u` returning zero. The binary’s nonzero exit is expected and explicitly suppressed.
