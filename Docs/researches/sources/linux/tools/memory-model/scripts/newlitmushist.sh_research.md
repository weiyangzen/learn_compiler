# Research: sources/linux/tools/memory-model/scripts/newlitmushist.sh

## Purpose
`newlitmushist.sh` updates an existing litmus history by running tests that are new or newer than their saved `.litmus.out` files. It avoids re-running the full suite after the initial baseline.

## Important APIs/Data Structures
The script uses `LKMM_DESTDIR` as the output history root and temporary list files for previously run tests, all C tests, process-filtered tests, new tests, changed tests, and the final needed list.

## Control Flow
It requires an existing `litmus` directory, mirrors any new directories into the destination, lists historical result files, selects current C tests with `mselect7 -arch C`, filters by process count, uses `sort | uniq -u` to find tests without output, generates shell tests for source-newer-than-output cases, merges both lists, and passes the result to `scripts/runlitmushist.sh`.

## Dependencies
Dependencies include POSIX shell utilities, `find`, `grep`, `sed`, `sort`, `uniq`, `xargs`, `mselect7`, and `runlitmushist.sh`. The script assumes source and destination relative pathnames match.

## Integration Points
It is the incremental counterpart to `initlitmushist.sh`. Its outputs refresh the history later consumed by `checklitmushist.sh` and `cmplitmushist.sh`.

## Risks
Deleted litmus tests are explicitly not handled, so stale `.out` files can remain in the history. Generated `if test ... -nt ...` commands are executed through a temporary shell script, so pathnames must be shell-safe.

## Test/Build Signals
The positive signal is `runlitmushist.sh` processing only the needed set. A quick validation is to touch a litmus file after baseline initialization and confirm only that test appears in the needed run list.
