# Research: sources/gcc/libstdc++-v3/testsuite/experimental/simd/driver.sh

## Purpose
Acts as the top-level SIMD testsuite harness, parsing options, compiling generated test variants, and managing execution/logging. The file is concise (414 non-comment lines) and is structured as a narrowly scoped regression/conformance probe rather than a reusable library implementation unit.

## Important APIs/Data Structures
- SIMD-facing API tokens in this file: `_GLIBCXX_SIMD_TESTTYPE`.
- Shell entry points: `usage`, `fail`, `xpass`, `xfail`, `pass`, `unsupported`, `write_log_and_verbose`, `matches`, `test_selector`, `read_src_option`, `log_output`, `verify_compilation`, `verify_test`.
- Runtime state is carried in shell variables such as `type` and related option-derived flags.

## Control Flow
- The script starts by parsing command-line options in a `while`/`case` loop, normalizing both long and clustered short options into shared state variables.
- `usage` is a pure help path that prints invocation syntax and exits early when requested.
- When percentage mode is enabled, `inc_progress` serializes progress updates through `flock` and a `.progress` file so concurrent jobs can share one counter safely.
- After deriving the test name, the script may short-circuit on the `--only` filter before any compile or run work starts.
- The remaining path derives ABI-specific compiler defines, compiles the selected `.cc` source into an executable, then records results in `.log` and `.sum` side files.

## Dependencies
- The harness expects common POSIX tooling to exist, including `awk`, `sed`, `flock`, `trap`, `timeout`.

## Integration Points
- This file integrates into the libstdc++ testsuite by living under `testsuite/experimental/...`, so its result contributes to conformance/regression coverage for the Library Fundamentals TS implementation.
- The harness is the glue between individual SIMD sources in `tests/`, ABI/type expansion, compiler invocation, simulator forwarding, and dejagnu-style summary artifacts.

## Risks
- SIMD behavior is highly target-sensitive; availability of builtins, ABI tags, simulator setup, and timeout behavior can all influence whether failures reflect library bugs or environment mismatches.
- As a shell harness, quoting, temporary-file hygiene, and concurrent execution semantics are ongoing maintenance risks alongside pure library correctness.

## Test/Build Signals
- There are no leading dg directives in the file body, so build/run behavior is likely supplied by the surrounding harness or generated makefile rules rather than by inline dejagnu metadata.
- The harness emits `.log` and `.sum` artifacts, which matches libstdc++ testsuite reporting conventions and makes failures consumable by higher-level runners.
- Environment variables such as `GCC_TEST_RUN_EXPENSIVE` and `GCC_TEST_SIMULATOR` alter coverage breadth and execution routing without editing the script.
