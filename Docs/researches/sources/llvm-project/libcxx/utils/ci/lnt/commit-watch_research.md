# Research: sources/llvm-project/libcxx/utils/ci/lnt/commit-watch

## Purpose
Polls git and an LNT server to print libc++ commits that still need benchmarking.

## Important APIs/Data Structures
directory_path, api, get_benchmarked_commits, git_rev_list, git_sort_revlist, get_all_libcxx_commits, main loop.

## Control Flow
The script repeatedly fetches origin, computes commits touching libcxx/include or libcxx/src, queries LNT machine runs for git_sha values, subtracts benchmarked commits, sorts candidates chronologically, and prints the newest unbenchmarked SHA when it changes.

## Dependencies
Depends on git, curl, LNT JSON API /api/db_default/v4, Python json/logging/subprocess/time.

## Integration Points
Used by lnt/run-benchbot in polling mode to discover work for continuous benchmark bots.

## Risks
The script runs indefinitely. It assumes LNT run records contain git_sha and that origin history is available. It chooses the most recent unbenchmarked commit, not necessarily the oldest gap.

## Test/Build Signals
Signals are printed commit SHAs, logging, and LNT/git query failures.
