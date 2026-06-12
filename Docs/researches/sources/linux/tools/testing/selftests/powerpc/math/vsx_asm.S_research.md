# Research: sources/linux/tools/testing/selftests/powerpc/math/vsx_asm.S

## Purpose
Implements VSX register check and preemption helper routines used by the VSX math selftest.

## Important APIs/Data Structures
Exports routines such as `check_vsx` and `preempt_vsx`, wrapping `load_vsx`/`store_vsx` helpers and using atomic/control-flow instructions to coordinate repeated checks.

## Control Flow
The C test supplies expected and observed buffers. Assembly loads VSX state, executes a loop that can be preempted, stores state back, and compares buffers to report corruption.

## Dependencies
Includes `basic_asm.h` and `vsx_asm.h`; requires VSX assembler/hardware support and the math Makefile build flags.

## Integration Points
Linked into `vsx_preempt` as the architecture-specific register exerciser and comparator.

## Risks
VSX overlaps floating/vector register state, so incorrect save/restore assumptions can cause subtle corruption. Alignment and buffer size must match 64 VSX registers when used.

## Test/Build Signals
Successful assembly and a passing `vsx_preempt` run indicate the helper can preserve and verify VSX state through scheduler activity.
