# Research: sources/llvm-project/bolt/utils/bughunter.sh

## Purpose
This shell utility narrows a BOLT-induced failure to a function list or a `-max-funcs` boundary by repeatedly optimizing subsets of an input binary and testing whether the failure reproduces.

## Important APIs/data structures
It is driven by environment variables such as `BOLT`, `BOLT_OPTIONS`, `INPUT_BINARY`, `PRE_COMMAND`, `POST_COMMAND`, `TIMEOUT_OR_CMD`, `COMMAND_LINE`, `GOLD_FILE`, `FUNC_NAMES`, `OFFLINE`, `MAX_FUNCS`, and `MAX_FUNCS_FLAG`. It uses temporary optimized binaries, output files, BOLT logs, and function-name files.

## Control flow
The script verifies the original binary, verifies the optimized binary fails, collects function names using `nm`, then binary-searches either function-list halves or numeric `MAX_FUNCS` ranges. Each iteration rebuilds with a narrowed option, runs or asks in offline mode, and adjusts the search range.

## Dependencies
It depends on Bash, `llvm-bolt`, `nm`, `grep`, `egrep`, `sort`, `split`, `timeout`, `cmp`, and standard coreutils.

## Integration points
It is a developer debugging tool for BOLT regressions and emits a reproduction command for the narrowed failing subset.

## Risks
The script uses unquoted variables in several command positions, making paths with spaces unsafe. Offline mode depends on manual input. It removes temporary files at the end and assumes they exist.

## Test/build signals
The useful terminal signal is either `The function(s) that failed are in ...`, `The item that failed is ...`, or `Unable to reproduce bug.`
