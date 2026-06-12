# Research: sources/linux/lib/list_debug.c

## Purpose
This file provides debug validation helpers for Linux intrusive doubly linked lists, reporting list corruption before add/delete operations proceed.

## Important APIs/Data Structures
- `__list_add_valid_or_report()` checks new/prev/next pointer consistency before insertion.
- `__list_del_entry_valid_or_report()` checks prev/next linkage before deletion.
- Both helpers emit `CHECK_DATA_CORRUPTION()` diagnostics and return a boolean validity result.
- The functions are exported for list debug instrumentation.

## Control Flow
- Add validation compares `next->prev`, `prev->next`, and duplicate insertion of `new` against expected relationships.
- Delete validation checks that `prev->next` and `next->prev` still point at the entry.
- On first failed condition the helper reports corruption and returns false; otherwise it returns true.
- Callers in list debugging paths decide whether to proceed based on the boolean.

## Dependencies
- Includes Linux export, list, bug, kernel, and rculist headers.
- Depends on list_head layout and corruption reporting macros.

## Integration Points
- Integrated into debug-enabled list operations to catch misuse by any kernel subsystem using `struct list_head`.
- The exported helpers can be called from inline list routines or modules needing the same validation.

## Risks
- Diagnostics may expose corrupted pointer values but cannot recover the corrupted data structure.
- The checks are only as strong as callers that use them; unchecked list operations can still corrupt lists silently.
- False assumptions about concurrent list mutation can trigger reports even if individual pointer writes are locally correct.

## Test/Build Signals
- Build signal: list debug configuration compiles and exports validation helpers.
- Runtime signal: intentional list misuse tests or fault injection produce corruption reports instead of silent memory damage.
