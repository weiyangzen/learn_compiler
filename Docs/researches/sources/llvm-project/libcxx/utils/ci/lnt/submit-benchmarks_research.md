# Research: sources/llvm-project/libcxx/utils/ci/lnt/submit-benchmarks

## Purpose
Submits an LNT JSON benchmark report to an LNT server.

## Important APIs/Data Structures
main, CLI args report, --lnt-url, --test-suite, --dry-run, -v, nested run helper.

## Control Flow
The script parses args, configures logging, creates a temp venv, installs llvm-lnt, and runs lnt submit against the requested test suite URL unless dry-run is set.

## Dependencies
Depends on python3 venv/pip, llvm-lnt, network access to LNT, and the JSON report from run-benchmarks.

## Integration Points
Called by run-benchbot after generating a benchmark JSON report.

## Risks
Submission can fail due to credentials/server availability/schema mismatch. Dry-run skips execution but still logs commands when verbose.

## Test/Build Signals
Signals are lnt submit exit status and logging; successful server ingestion is the final integration signal.
