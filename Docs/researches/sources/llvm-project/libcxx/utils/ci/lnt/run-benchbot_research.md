# Research: sources/llvm-project/libcxx/utils/ci/lnt/run-benchbot

## Purpose
Orchestrates libc++ benchmark bot runs for named benchmark machines and optional LNT submission.

## Important APIs/Data Structures
CLI options --llvm-root, --build-dir, --lnt-url, --filter, builder names apple-m5-clang21/apple-m5-xcode26, next_available_path, run_benchmarks.

## Control Flow
The script selects compiler and benchmark-suite commit by builder, diagnoses tools, runs run-benchmarks for explicit commits or polls commit-watch forever, stores JSON results under build dir, and submits them when --lnt-url is provided.

## Dependencies
Depends on bash, cmake, ninja, compilers, run-benchmarks, submit-benchmarks, commit-watch, optional SPEC_DIR, and LNT URL.

## Integration Points
Used by continuous performance infrastructure to benchmark libc++ revisions and upload results to LNT.

## Risks
Only known builder names are accepted. Polling mode requires LNT URL and can loop forever. SPEC inclusion depends on environment path existence.

## Test/Build Signals
Signals are JSON reports, LNT submissions, tool-version logs, and subprocess exit failures.
