# Research: sources/linux/tools/memory-model/scripts/hwfnseg.sh

## Purpose
`hwfnseg.sh` computes the optional hardware-specific filename segment used by LKMM litmus history scripts. It centralizes the mapping from `LKMM_HW_MAP_FILE` to an output suffix.

## Important APIs/Data Structures
The input is the environment variable `LKMM_HW_MAP_FILE`. The output is the shell variable `hwfnseg`, set to an empty string for LKMM runs or `.$LKMM_HW_MAP_FILE` for hardware-mapped runs.

## Control Flow
The script performs a single `test -z "$LKMM_HW_MAP_FILE"` branch. There are no functions and no side effects beyond assigning `hwfnseg`.

## Dependencies
It requires only POSIX shell builtins. It is intended to be sourced, not executed, so the assignment is visible to the caller.

## Integration Points
`checkghlitmus.sh` uses `hwfnseg` when matching preexisting `.litmus${hwfnseg}.out` files. This keeps hardware runs from colliding with plain LKMM output files.

## Risks
The script does not sanitize `LKMM_HW_MAP_FILE`; callers that use `hwfnseg` in shell-generated commands must still quote or validate paths. Executing rather than sourcing it would lose the variable assignment.

## Test/Build Signals
The expected smoke signal is `. scripts/hwfnseg.sh` producing `hwfnseg=` when `LKMM_HW_MAP_FILE` is empty and `hwfnseg=.AArch64` when `LKMM_HW_MAP_FILE=AArch64`.
