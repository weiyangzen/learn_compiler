# Research: sources/linux/arch/hexagon/mm/uaccess.c

## Purpose
This file implements the Hexagon `__clear_user` primitive. It is the C-side complement to the assembly raw user-copy routines, responsible for zeroing a user buffer while handling faults through the generic uaccess machinery.

## Important APIs/Data Structures
The single architecture API here is `__clear_user_hexagon(void __user *dest, unsigned long count)`, which returns the number of bytes not cleared on fault just like generic `__clear_user` semantics require. There are no local data structures.

## Control Flow
The function iterates over the target range with user-access-safe stores, relying on the surrounding uaccess and page-table machinery to stop on invalid memory and report residual bytes. Its flow is intentionally compact because the routine is a thin architecture specialization.

## Dependencies
It depends on generic type, uaccess, and page-table headers. The implementation also relies on the architecture’s fault-handling and access-check paths being correctly wired so a bad user pointer does not crash the kernel.

## Integration Points
The symbol is exported to modules through `kernel/hexagon_ksyms.c` and participates in the broader uaccess layer alongside `raw_copy_from_user` and `raw_copy_to_user`. Generic APIs such as `clear_user()` can route here on Hexagon.

## Risks
User-memory clearing sits on a privilege boundary, so fault accounting and bounds behavior must be exact. A bug here could leave partially initialized user buffers or trigger kernel faults from invalid user pointers.

## Test/Build Signals
Compile coverage is unconditional. Runtime validation should verify successful clearing of valid user memory and correct residual-byte reporting when the destination faults mid-range.
