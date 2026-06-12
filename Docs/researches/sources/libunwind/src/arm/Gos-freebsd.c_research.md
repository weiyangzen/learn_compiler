# Research: sources/libunwind/src/arm/Gos-freebsd.c

## Purpose
This file provides the ARM FreeBSD signal-frame and syscall-frame classifier plus the corresponding cursor reconstruction logic.

## Important APIs/Data Structures
- `arm_handle_signal_frame(unw_cursor_t *)` reconstructs cursor register locations for recognized signal-related frames.
- `unw_is_signal_frame(unw_cursor_t *)` inspects instruction words or calling patterns to classify the current frame.
- `sigcontext`/`ucontext` offsets from `offsets.h` determine where saved registers are read from.
- The file also recognizes a syscall frame class and maps it into `UNW_ARM_FRAME_SYSCALL`.

## Control Flow
The file first distinguishes syscall frames from signal-return frames by inspecting instruction words, then either rewrites a few live register mappings for syscall unwinding or rebuilds the entire saved-register table from the FreeBSD `ucontext` layout stored on the stack.

## Dependencies
- Depends on `unwind_i.h`, `offsets.h`, and `signal.h`.
- Linux and FreeBSD variants also depend on exact kernel/libc trampoline instruction encodings and saved-context layout.
- Direct includes in the file: `<stdio.h>`, `<signal.h>`, `"unwind_i.h"`, `"offsets.h"`, `"ex_tables.h"`.
- Locally defined functions or helpers include: `files`, `unw_is_signal_frame`.

## Integration Points
- `arm/Gstep.c` calls `unw_is_signal_frame()` before any other stepping strategy and delegates successful matches to `arm_handle_signal_frame()`.
- Resume logic depends on the signal-context metadata stored here remaining consistent with `Gresume.c`.
- The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files.

## Risks
- These files encode OS-version-specific assumptions about signal trampolines and saved contexts, so kernel or libc changes can break unwinding abruptly.
- The `other` variant is intentionally incomplete, which is safer than pretending support exists but still means non-covered platforms will stop unwinding at signals.
- The listed source is 132 lines long, so review effort should be scaled to a relatively moderate implementation surface.

## Test/Build Signals
The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files. Signal-related behavior is typically validated only by integration tests that actually cross a signal trampoline on the relevant OS.
