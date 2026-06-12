# Research: sources/llvm-project/libcxx/utils/ci/lnt/run-benchmarks

## Purpose
Builds libc++ at one commit, runs benchmarks from a test-suite commit, and emits an LNT JSON report.

## Important APIs/Data Structures
directory_path, gather_machine_information, gather_run_information, dict_to_params, main, nested run helper.

## Control Flow
The script creates a temp build dir and venv, installs llvm-lnt, builds libc++ with build-at-commit, runs test-at-commit benchmark lit tests with speed/C++26 params and optional SPEC/filter, consolidates LNT text, then invokes lnt importreport with machine/run metadata.

## Dependencies
Depends on python3 venv/pip, llvm-lnt, git, build-at-commit, test-at-commit, consolidate-benchmarks, compiler, optional system_profiler/xcrun on Darwin.

## Integration Points
Called by run-benchbot and feeds submit-benchmarks/LNT dashboards.

## Risks
Build and benchmark failures are allowed to continue in some phases to permit empty/partial reports. Machine metadata is platform-specific and assumes Darwin keys when on macOS.

## Test/Build Signals
Signals are output JSON report, logs, LNT importreport success, and benchmark artifacts in the temp build tree.
