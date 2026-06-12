# Research: sources/linux/tools/memory-model/scripts/checklitmus.sh

## Purpose
`checklitmus.sh` is a small wrapper that runs one litmus test and immediately judges the generated output against the test's expected result annotation. It is the single-file check primitive used by higher-level LKMM scripts.

## Important APIs/Data Structures
The only input is `$1`, a `.litmus` pathname. The script relies on environment variables already established by `parseargs.sh`, especially destination directory, herd options, timeout, and optional hardware mapping.

## Control Flow
It invokes `scripts/runlitmus.sh $1` to generate the `.out` file, then invokes `scripts/judgelitmus.sh $1` to compare observed behavior with the litmus `Result:` comment. There is no local argument validation and no explicit exit aggregation; the final command's status determines the script status.

## Dependencies
It depends on `runlitmus.sh` for execution and `judgelitmus.sh` for result interpretation. The caller is expected to run it from `tools/memory-model` with the LKMM environment already configured.

## Integration Points
This wrapper is called by `checktheselitmus.sh` and can be used by developers to check a single changed test. It bridges the execution and judging scripts without duplicating either script's logic.

## Risks
Because `$1` is unquoted, paths containing shell metacharacters or whitespace are unsafe. Missing environment setup can make `runlitmus.sh` use defaults or fail in ways this wrapper does not diagnose.

## Test/Build Signals
A passing run creates or updates the destination `.litmus.out` and exits with the judge status. A verification mismatch appears through `judgelitmus.sh` output, typically with `!!!` text.
