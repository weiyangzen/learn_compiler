# Research: sources/linux/tools/memory-model/scripts/checklitmushist.sh

## Purpose
`checklitmushist.sh` reruns previously recorded C litmus tests and compares the fresh outputs with historical `.litmus.out` files. It is intended to detect LKMM or herd behavior changes across a known test history.

## Important APIs/Data Structures
The script sources `parseargs.sh` and uses `LKMM_DESTDIR` as the historical result root. It creates a temporary mirror of the litmus directory structure under `/tmp/checklitmushist.sh.$$/results`, writes new run output there, copies each generated output back beside the historical file as `.litmus.out.new`, and passes test paths to `cmplitmushist.sh`.

## Control Flow
It first requires an existing `litmus` repository. It mirrors the directory tree into the temporary results directory, finds previously run `.litmus.out` files, filters by process count, redirects `LKMM_DESTDIR` to the temporary result root, runs `scripts/runlitmushist.sh` on the filtered list, restores the original destination, copies new output files to the old tree with `.new` suffixes, then runs `scripts/cmplitmushist.sh`.

## Dependencies
Dependencies include POSIX shell utilities, `awk`, `find`, `grep`, `sed`, `cp`, `runlitmushist.sh`, and `cmplitmushist.sh`. It assumes relative litmus paths are stable between the local `litmus` checkout and the result directory.

## Integration Points
The script integrates historical initialization (`initlitmushist.sh` or `newlitmushist.sh`) with the comparison engine in `cmplitmushist.sh`. Its `.out.new` files become diagnostic artifacts for any result changes.

## Risks
The filter is named as excluding tests by `--procs`, but it applies `grep -L "^P${LKMM_PROCS}"` twice, which can be confusing and depends on litmus naming conventions. Generated shell fragments for copy commands are executed through `sed | sh`, so unusual pathnames are risky.

## Test/Build Signals
The authoritative signal is the exit status and summary from `cmplitmushist.sh`: exact matches, matching observations, timeouts, unknown primitives, or `!!! Result changed`. A useful smoke test is to run it against a small `LKMM_DESTDIR` seeded by a prior single-test run.
