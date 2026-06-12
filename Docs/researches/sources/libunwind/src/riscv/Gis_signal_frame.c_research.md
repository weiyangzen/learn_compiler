# Research: sources/libunwind/src/riscv/Gis_signal_frame.c

## Purpose
Detects whether a RISC-V cursor is currently at the Linux `rt_sigreturn` trampoline so the backend can switch from DWARF stepping to explicit signal-frame recovery.

## Important APIs/Data Structures
Main API is `unw_is_signal_frame(unw_cursor_t *cursor)`. Important data is the two hard-coded instruction words for the Linux stub plus the cursor IP and address-space memory accessor.

## Control Flow
On Linux it validates that IP is nonzero, aligned, and readable through `access_mem`, then reads two instructions at `ip` and `ip+4` and compares them against the expected `addi x17,zero,139` and `ecall` sequence. Non-Linux builds return `-UNW_ENOINFO`.

## Dependencies
Depends on `unwind_i.h`, `unw_get_accessors_int()`, and the stability of Linux’s RISC-V signal-return stub encoding.

## Integration Points
Used directly by `Gstep.c` before deciding whether to rebuild the cursor from a saved `sigcontext`.

## Risks
Main risk is kernel-stub drift: a changed signal trampoline would break detection until the constants are updated.

## Test/Build Signals
Runtime signal is successful recognition of real Linux RISC-V signal frames.
