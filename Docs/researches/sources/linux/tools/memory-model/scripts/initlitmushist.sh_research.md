# Research: sources/linux/tools/memory-model/scripts/initlitmushist.sh

## Purpose
`initlitmushist.sh` initializes a litmus-test result history by running all C-language litmus tests under a process-count limit and saving `.litmus.out` files. It establishes the baseline used later by history comparison scripts.

## Important APIs/Data Structures
It sources `parseargs.sh` for `LKMM_DESTDIR`, `LKMM_PROCS`, jobs, timeout, and herd options. Temporary files under `/tmp/initlitmushist.sh.$$` hold the complete C test list and the process-filtered list.

## Control Flow
The script creates a temp directory, clones the `litmus` repository if missing, mirrors its directory tree into `LKMM_DESTDIR` when needed, selects C litmus tests with `mselect7 -arch C`, filters out tests matching the process selector, and feeds the resulting list to `scripts/runlitmushist.sh`.

## Dependencies
Dependencies include `git`, `find`, `sed`, `grep`, `xargs`, `mselect7`, and `runlitmushist.sh`, plus herd/litmus tooling beneath `runlitmus.sh`. It must run from `tools/memory-model`.

## Integration Points
The produced `.litmus.out` files become the baseline for `newlitmushist.sh` and `checklitmushist.sh`. It also shares the same `LKMM_DESTDIR` directory layout as the GitHub check script.

## Risks
The script can consume substantial CPU and wall-clock time as `--procs` rises. It clones the current upstream repository rather than a pinned revision, so a baseline created on different days can cover different tests.

## Test/Build Signals
The direct signal is successful completion of `runlitmushist.sh` and populated `.litmus.out` files. For a controlled smoke test, use low `--procs`, `--jobs 1`, a short timeout, and a disposable `--destdir`.
