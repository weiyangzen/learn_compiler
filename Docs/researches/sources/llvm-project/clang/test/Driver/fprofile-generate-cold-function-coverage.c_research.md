# Research: sources/llvm-project/clang/test/Driver/fprofile-generate-cold-function-coverage.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fprofile-generate-cold-function-coverage.c`
Verifies that `-fprofile-generate-cold-function-coverage` expands into LLVM instrumentation flags like `--instrument-cold-function-only-path`, `--pgo-instrument-cold-function-only`, `--pgo-function-entry-coverage`, and `-fprofile-instrument=sample-coldcov`. This is backend-tooling oriented and ABI-adjacent because it defines profiling artifact naming and instrumentation mode.
