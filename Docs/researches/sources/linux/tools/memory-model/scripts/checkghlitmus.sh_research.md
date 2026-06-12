# Research: sources/linux/tools/memory-model/scripts/checkghlitmus.sh

## Purpose
`checkghlitmus.sh` updates or creates a local clone of the public `paulmckrcu/litmus` repository, finds C litmus tests that declare expected results, runs missing tests, and judges all relevant results against their embedded expectations. It is a higher-level LKMM regression helper for GitHub-hosted litmus tests.

## Important APIs/Data Structures
The script sources `scripts/parseargs.sh` for `LKMM_DESTDIR`, `LKMM_PROCS`, `LKMM_JOBS`, `LKMM_TIMEOUT_CMD`, and `LKMM_HW_MAP_FILE`, then sources `scripts/hwfnseg.sh` for hardware-specific output filename suffixes. Temporary list files under `/tmp/checkghlitmus.sh.$$` hold already-run tests, all C tests, result-bearing tests, process-count-filtered tests, and needed tests.

## Control Flow
It creates a temporary directory, clones `litmus` if absent, mirrors repository directories into `LKMM_DESTDIR` when needed, and builds a list of previous successful result files by matching `*.litmus${hwfnseg}.out`. It selects C tests with `mselect7 -arch C`, narrows them to tests with `Result:` expectations and no excluded process count, computes missing tests via `sort | uniq -u`, runs them through `scripts/runlitmushist.sh`, then pipes the full expected-result list into `scripts/judgelitmus.sh`.

## Dependencies
Runtime dependencies include POSIX shell utilities, `git`, `find`, `grep`, `sed`, `sort`, `uniq`, `xargs`, `mselect7`, `runlitmushist.sh`, and `judgelitmus.sh`. It assumes execution from `tools/memory-model` so relative `scripts/...` paths, `linux-kernel.cfg`, and the `litmus` directory are meaningful.

## Integration Points
The script is a consumer of the shared parse-argument contract and the hardware filename-suffix contract. Its outputs are the `.litmus.out` files generated under `LKMM_DESTDIR` and the `!!!` mismatch lines emitted by `judgelitmus.sh`, making it suitable for regression dashboards or manual release checks.

## Risks
It fetches an external repository without pinning a revision, so results can vary as upstream litmus tests change. The generated `mkdir -p` commands are built through `sed | sh`, which relies on repository paths being benign. Process filtering uses `grep -L "^P${LKMM_PROCS}"`, so unexpected litmus file formatting could include or exclude tests incorrectly.

## Test/Build Signals
Success is indicated by no `!!!` lines from the judge phase and by a zero status from `runlitmushist.sh`; run stderr is replayed if execution failed. Useful validation is `sh scripts/checkghlitmus.sh --procs 3 --jobs 1 --timeout 1m` from `tools/memory-model`, with `LKMM_DESTDIR` pointed at a disposable directory.
