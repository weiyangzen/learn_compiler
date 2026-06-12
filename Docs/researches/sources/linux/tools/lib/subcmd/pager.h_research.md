# Research: sources/linux/tools/lib/subcmd/pager.h

## Purpose
Declares the pager control API for subcommand tools.

## Important APIs/Data Structures
Declares `pager_init()`, `setup_pager()`, `pager_in_use()`, `pager_get_columns()`, and `force_pager()`.

## Control Flow
Header only; callers initialize the pager environment key, optionally force a pager, then call `setup_pager()` before producing long output.

## Dependencies
Implemented by `pager.c`.

## Integration Points
Used by parse-options usage output and command help paths.

## Risks
The API is process-wide; there is no object handle or reset operation. Consumers must account for stdout/stderr redirection after setup.

## Test/Build Signals
Compile consumers and run integration tests that verify output remains readable with and without a pager.
