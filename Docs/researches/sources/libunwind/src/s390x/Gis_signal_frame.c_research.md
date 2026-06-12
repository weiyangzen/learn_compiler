# Research: sources/libunwind/src/s390x/Gis_signal_frame.c

## Purpose
Detects whether an S390X cursor is positioned at a Linux signal-return trampoline. The backend uses this explicit detector because unwind metadata is often missing for those stubs.

## Important APIs/Data Structures
Main API is `unw_is_signal_frame(unw_cursor_t *cursor)`. Important data is the two 16-bit S390X syscall opcodes for `sigreturn` and `rt_sigreturn`, the cursor IP, and the address-space memory accessor.

## Control Flow
Aligns IP down to an 8-byte boundary so one read cannot cross a page boundary, reads a word through `access_mem`, extracts the relevant 16-bit instruction, and compares it against `0x0a77` and `0x0aad`. Returns `1`, `2`, `0`, or a negative read error. Non-Linux builds return `-UNW_ENOINFO`.

## Dependencies
Depends on `unwind_i.h`, the address-space accessor table, and Linux S390X restorer-stub encodings.

## Integration Points
Used directly by `Gstep.c` before deciding whether to rebuild the cursor from saved signal-context structures.

## Risks
Main risk is trampoline-pattern drift if kernel or libc signal restorers change.

## Test/Build Signals
Runtime signal is successful recognition of real S390X signal-return trampolines.
