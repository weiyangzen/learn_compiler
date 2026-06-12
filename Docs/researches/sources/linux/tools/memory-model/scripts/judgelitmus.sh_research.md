# Research: sources/linux/tools/memory-model/scripts/judgelitmus.sh

## Purpose
`judgelitmus.sh` interprets a generated litmus `.out` file and verifies it against the expected `Result:` annotation in the corresponding `.litmus` file. It is the verdict engine for single-test and batch LKMM checks.

## Important APIs/Data Structures
The script consumes one litmus pathname and relies on `LKMM_DESTDIR` plus the hardware suffix from `hwfnseg.sh` to locate the result file. It extracts expected result classes such as `Never`, `Sometimes`, `Always`, and `DEADLOCK`, then compares them to herd `Observation` output and diagnostic failures.

## Control Flow
The script derives paths, reads expected metadata from the litmus source, checks for missing output or tool errors, normalizes observed outcomes, and emits mismatch diagnostics when observed and expected results diverge. It exits nonzero for verification mismatches so wrappers can aggregate failures.

## Dependencies
It depends on POSIX shell tools such as `grep`, `sed`, `awk`, and `test`, plus the output format emitted by `runlitmus.sh`/`herd7`. It assumes litmus files use the kernel memory-model comment convention for expected results.

## Integration Points
`checklitmus.sh`, `checktheselitmus.sh`, and `checkghlitmus.sh` call this script after execution. The `!!!` marker is the key integration point for scripts that summarize failures.

## Risks
The script is tightly coupled to herd output wording and to the expected-result comment format. If herd changes observation formatting or litmus comments drift, tests can be classified as syntax/tool failures instead of semantic mismatches.

## Test/Build Signals
A clean run exits zero and prints a non-alarming verdict for the test. Regression signal is a nonzero exit and a `!!!` diagnostic naming the litmus file and expected versus observed outcome.
