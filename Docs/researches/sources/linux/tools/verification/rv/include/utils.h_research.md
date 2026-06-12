# Research: sources/linux/tools/verification/rv/include/utils.h

## Purpose

`utils.h` declares shared RV diagnostic helpers and a path-size constant.

## Important APIs/Data Structures

`MAX_PATH`, `debug_msg()`, `err_msg()`, and global `config_debug` are the important interfaces.

## Control Flow

Code emits errors through `err_msg()` and verbose messages through `debug_msg()` when `config_debug` is enabled.

## Dependencies

It is standalone at the header level.

## Integration Points

All RV source files use it for consistent stderr output.

## Risks

The global debug flag is process-wide. Fixed `MAX_PATH` can truncate very long tracefs paths if used without checking.

## Test/Build Signals

Runtime `-v` output and normal error messages validate the helper interface.
