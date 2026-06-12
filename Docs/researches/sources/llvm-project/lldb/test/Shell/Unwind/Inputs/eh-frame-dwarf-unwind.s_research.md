# Research: sources/llvm-project/lldb/test/Shell/Unwind/Inputs/eh-frame-dwarf-unwind.s

## Purpose
Base assembly fixture for unwinding through a nonstandard call sequence described by DWARF `.eh_frame` CFI.

## Important APIs/Data Structures
Defines `bar`, `foo`, and `asm_main`; `foo` contains CFI escape bytes and manually adjusts the return address by `0x47`.

## Control Flow
`asm_main` pushes an adjusted return address and jumps to `foo`; `foo` calls `bar`, computes the real return address, and jumps back. Parent tests verify LLDB follows the CFI rather than naive prologue analysis.

## Dependencies
Depends on x86_64 assembler CFI support and LLDB `.eh_frame` unwinder.

## Integration Points
Core fixture for LLDB tests preferring DWARF unwind plans for nonstandard calling conventions.

## Risks
If LLDB ignores CFI or misreads the escape, the unwind chain points at the wrong return address.

## Test/Build Signals
No local RUN lines; parent checks validate the backtrace/unwind result.
