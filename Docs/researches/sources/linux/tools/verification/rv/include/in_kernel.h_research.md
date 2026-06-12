# Research: sources/linux/tools/verification/rv/include/in_kernel.h

## Purpose

`in_kernel.h` declares the RV tool interface for listing and running in-kernel monitors.

## Important APIs/Data Structures

`ikm_list_monitors(char *container)` and `ikm_run_monitor(char *monitor, int argc, char **argv)` are the exported APIs.

## Control Flow

`rv.c` calls these functions from the `list` and `mon` subcommands.

## Dependencies

The header itself has no includes; implementations depend on tracefs and RV support.

## Integration Points

It links the top-level CLI to `src/in_kernel.c`.

## Risks

The sparse header gives no semantic detail, so callers must know return conventions from implementation.

## Test/Build Signals

Successful compilation of `rv.c` and `in_kernel.c` validates the declarations.
