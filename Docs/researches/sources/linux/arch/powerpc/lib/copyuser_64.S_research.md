# Research: sources/linux/arch/powerpc/lib/copyuser_64.S

## Purpose
This file implements the main 64-bit `__copy_tofrom_user` backend, including aligned and unaligned copy paths, exact partial-fault handling, and a special 4 KiB page-copy fast path.

## Important APIs/Data Structures
The exported symbols are `__copy_tofrom_user` and `__copy_tofrom_user_base`. The file uses feature-fixup sections for runtime dispatch, `lex`/`stex` exception-table macros, and a stack convention that saves the original destination, source, and size for recovery logic.

## Control Flow
Entry can be feature-patched to branch to `__copy_tofrom_user_power7`. Otherwise the routine checks for a 4 KiB-aligned, page-sized transfer and may enter `.Lcopy_page_4K`. The main body distinguishes destination-aligned, source-aligned, source-unaligned, and destination-unaligned cases, with separate loops for large aligned doubleword copies and short tails. Exception handlers calculate the first unmodified destination byte, attempt bytewise completion for load faults, and return the number of bytes not copied. Store faults may still copy a few more bytes if the failing store straddled a page boundary.

## Dependencies
It depends on user-copy exception-table semantics, feature-fixup macros, architecture endianness helpers, and PowerPC ABI stack conventions.

## Integration Points
This is the architecture uaccess primitive that generic `copy_to_user`/`copy_from_user` style code ultimately relies on. It also integrates with the Power7-specialized helper as a runtime alternate.

## Risks
This is one of the most fault-sensitive files in the directory. The handlers depend on exact instruction sizing, register offsets, and endianness-aware unaligned reconstruction. Any mistake would break user-copy correctness or kernel fault recovery.

## Test/Build Signals
The object is part of `obj64-y`, exports both entry points, and contains an explicit `SELFTEST_CASE` hook plus the 4 KiB fast path fallback. Its strongest validation comes from architecture-wide uaccess use rather than an isolated unit test.
