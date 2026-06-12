# Research: sources/linux/tools/testing/selftests/tc-testing/tdc_batch.py

## Purpose
Generates a single tc batch file containing many flower filter add, replace, or delete commands for stress and scale tests.

## Important APIs/Data Structures
CLI arguments define device, output file, line count, handle start, skip mode, shared action, priority behavior, operation, and source MAC prefix. Formatter functions build add, replace, and delete filter commands.

## Control Flow
Argument parsing normalizes defaults, chooses `skip_hw` or `skip_sw`, caps generated commands when priority must vary, chooses the formatter, then iterates MAC-address bytes until the requested number of filter commands has been written.

## Dependencies
Uses Python `argparse` and a writable output path. Generated commands target `tc filter ... flower ... action drop` and are intended for later consumption by `tc -batch` or TDC cases.

## Integration Points
Called directly by tests or indirectly by `tdc_multibatch.py` to populate `$BATCH_FILE`/batch directories defined in `tdc_config.py`.

## Risks
The script opens the output path immediately and overwrites it. Very large counts produce large files and only the `--prio` path caps at `0x4000`; callers must manage disk and cleanup.

## Test/Build Signals
No build step. Success is an exit zero after the requested command count is emitted; generated batch syntax is validated later by tc execution.
