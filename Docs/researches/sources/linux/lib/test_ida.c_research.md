# Research: sources/linux/lib/test_ida.c

## Purpose
- Runs in-kernel regression checks for the IDA allocator API, covering allocation order, frees, destroy behavior, leaf handling, maximum IDs, exceptional-entry conversion, bad frees, existence checks, and first-ID lookup.

## Important APIs/Data Structures
- `IDA_BUG_ON()` counts checks and dumps the IDA plus stack on failure.
- `ida_check_alloc()`, `ida_check_destroy()`, `ida_check_leaf()`, `ida_check_max()`, `ida_check_conv()`, `ida_check_bad_free()`, and `ida_check_find_first()` each cover a specific IDA behavior.
- `DEFINE_IDA(ida)` provides the global allocator under test.
- `ida_checks()` is the module init function and `ida_exit()` is a no-op exit.

## Control Flow
- Module init verifies the IDA starts empty, then runs each check sequence against the same global IDA after each helper restores emptiness.
- Allocation tests fill ranges, free selected IDs, allocate again, and assert returned IDs or errors.
- Bad-free tests intentionally trigger `not allocated` warnings while ensuring the allocator remains consistent.
- At the end, the module logs passed versus run counts and returns a status based on whether all checks passed.

## Dependencies
- Depends on `<linux/idr.h>` for IDA APIs and module infrastructure for init/exit.
- Uses kernel logging and stack dump support through `dump_stack()`.

## Integration Points
- Integrates as a loadable or built-in lib test for IDA changes.
- The check set mirrors internal allocator edge cases such as bitmap leaves and XArray exceptional entries.

## Risks
- The return expression appears inverted: it returns 0 when not all tests passed and `-EINVAL` when all tests passed, so harnesses must know this module's convention or treat logs as authoritative.
- Intentional bad frees produce warnings that should be ignored only within the marked log section.

## Test/Build Signals
- Primary signal is the log line `IDA: X of Y tests passed`.
- Failures also produce stack dumps from `IDA_BUG_ON()`.
- A clean allocator should be empty after every helper and at module end.
