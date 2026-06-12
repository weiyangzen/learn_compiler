# Research: sources/linux/arch/microblaze/lib/uaccess_old.S

## Purpose
Implements a low-level user/kernel copy routine with exception-table recovery.

## Important APIs/Data Structures
Defines `__copy_tofrom_user(char *to, char *from, int len)` and uses aggressive loop-unrolled macros (`COPY`, `COPY_80`) paired with `__ex_table` fixups.

## Control Flow
The function first fast-paths zero length, then checks pointer/count alignment. Aligned copies use large unrolled word-transfer blocks guarded by exception-table entries so faults branch to a fixup label that computes the remaining byte count. Misaligned or tail portions fall back to byte-wise copying. The return value is zero on success or the number of uncopied bytes on fault.

## Dependencies
Depends on page/uaccess ABI expectations and exception-table semantics used by the kernel fault machinery.

## Integration Points
Exported for broader kernel use and referenced from `microblaze_ksyms.c`. Page-fault exception-table support in `fault.c` is part of its correctness story.

## Risks
This is fault-tolerant assembly touching user memory directly; wrong fixup offsets or remaining-byte calculations would produce silent corruption or bad short-copy results.

## Test/Build Signals
Build signal is the global symbol and export. Runtime signal is correct short-copy behavior when copying from/to invalid user pages.
