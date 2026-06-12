# Research: sources/linux/arch/mips/lib/strncpy_user.S

## Purpose
- Implements the low-level `__strncpy_from_user_asm` helper that copies a NUL-terminated user string into kernel memory with fault handling.

## Important APIs/Data Structures
- `__strncpy_from_user_asm` is exported and returns `-EFAULT`, the copied length, or the full limit when the buffer fills without hitting NUL.

## Control Flow
- The loop reads one byte from user memory using legacy or EVA loads, stores it into the kernel buffer, tracks the copied length, and stops on NUL or when the requested count is reached.
- A wraparound check rejects user pointers that cross into kernel space, and exception-table entries route faults to `.Lfault` to return `-EFAULT`.

## Dependencies
- Depends on MIPS assembly support, export support, exception tables, and optional EVA user-access instructions.

## Integration Points
- Backs the higher-level user-string copy helpers used by system-call and procfs-style code paths.

## Risks
- This code sits on the user/kernel memory boundary; mistakes can leak data, fault incorrectly, or mishandle pointer wraparound.

## Test/Build Signals
- Correct copied-length and `-EFAULT` behavior on valid and invalid user pointers is the functional signal.
