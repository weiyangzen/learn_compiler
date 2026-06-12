# Research: sources/llvm-project/.github/workflows/libcxx-run-benchmarks.yml

## Purpose
Runs libc++ benchmarks on demand from issue comments.

## Important APIs/data structures
Single `run-benchmarks` job triggered by `issue_comment`, with `CC` and `CXX` environment set to clang-22.

## Control flow
It prepares a virtual environment, extracts PR information, updates the triggering comment with a job link, builds/runs baseline and candidate benchmark sets, compares results, and updates the comment.

## Dependencies
Depends on GitHub API permissions, libc++ benchmark scripts, clang-22, Python tooling, and issue comment command conventions.

## Integration points
Enables maintainers to request performance comparisons without adding benchmarks to every PR run.

## Risks
Comment-triggered workflows need careful permission handling; benchmark noise and runner variability can affect conclusions.

## Test/build signals
Baseline/candidate benchmark completion and comparison comment update are the signals.
