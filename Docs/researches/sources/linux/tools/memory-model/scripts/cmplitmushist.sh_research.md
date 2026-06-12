# Research: sources/linux/tools/memory-model/scripts/cmplitmushist.sh

## Purpose
`cmplitmushist.sh` compares historical LKMM litmus output files with freshly generated `.out.new` files and classifies differences. It is the comparison stage for history regression checks.

## Important APIs/Data Structures
The script reads base pathnames from stdin and compares `&.out` with `&.out.new`. Its `comparetest()` function updates counters for unknown macros, timeouts, exact matches, matching `Observation` lines, missing observations, matching result classes, and changed results. Temporary normalized outputs are stored under `/tmp/cmplitmushist.sh.$$`.

## Control Flow
Input pathnames are transformed into shell calls to `comparetest old new`, sourced, and captured. Each comparison first handles unknown macros, then timeout status 124, then ignores volatile timing/resource lines for exact comparisons, then progressively compares observation lines and observation result tokens. A summary is printed to stderr and the script exits nonzero only when result classes changed.

## Dependencies
It uses POSIX shell plus `grep`, `sed`, `awk`, `cmp`, `expr`, and temporary files. It assumes herd output contains stable `Observation` lines and that timeout output starts with `Command exited with non-zero status 124`.

## Integration Points
`checklitmushist.sh` feeds this script after producing `.out.new` files. Its `!!!` summary lines are the integration signal consumed by humans or automation looking for behavioral regressions.

## Risks
It generates and sources a temporary shell script from stdin pathnames, so pathnames must be trusted and shell-safe. Comparisons deliberately ignore resource usage and time lines, which is appropriate for regression checks but can hide performance regressions.

## Test/Build Signals
Positive signals include exact matches or matching observation classifications. Failure is specifically `!!! Result changed` with exit status 1; unknown primitives and timeouts are highlighted but do not by themselves force failure.
