# Research: sources/libunwind/src/x86_64/Gstep.c

## Purpose
Implements the main x86_64 frame-advance operation for libunwind.

## Important APIs/Data Structures
`unw_step()`, `dwarf_step()`, `unw_is_signal_frame()`, `x86_64_handle_signal_frame()`, `DWARF_LOC()`, `DWARF_VAL_LOC()`.

## Control Flow
Uses DWARF first and accepts normal success when a valid caller frame is found. If DWARF fails with missing info, it falls back to special cases for signal trampolines, PLT stubs, Linux vsyscall addresses, and frame-pointer walking with an extra invalid-RIP fixup path for bad function-pointer calls. It also toggles memory validation in conservative local builds.

## Dependencies
Consumes signal-frame helpers from the OS-specific files, frame metadata from [unwind_i.h](/home/sansha-2/Github/learn_compiler/sources/libunwind/src/x86_64/unwind_i.h), and optional `asm/vsyscall.h` constants.

## Integration Points
This is the core engine behind almost every unwind test in `tests/Makefile.am`. `Lstep.c` compiles the local-only form, and `Gtrace.c` uses it to learn fast-trace frame patterns.

## Risks
Large parts of the fallback path are heuristic and deliberately architecture-specific. Incorrect validation, bad RBP guesses, or stale signal-trampoline byte patterns can silently truncate or misdirect a backtrace.

## Test/Build Signals
Directly exercised by `Gtest-bt`, `Gtest-trace`, `Gtest-concurrent`, `Gtest-dyn1`, `Gtest-resume-sig`, `Ltest-mem-validate`, and many IA64/AArch64 comparison tests.
