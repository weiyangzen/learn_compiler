# Research: sources/linux/tools/testing/selftests/powerpc/mm/wild_bctr.c

## Purpose
Tests behavior when branching through a wild count-register target and verifies GPR state is preserved across the resulting fault.

## Important APIs/Data Structures
Defines `BAD_NIP`, register poison macros, `save_regs()`, signal handlers, `poison_regs()`, `check_regs()`, `dump_regs()`, `test_wild_bctr()`, and `main()`.

## Control Flow
The test poisons registers with recognizable patterns, attempts a bad indirect branch (`bctr`) target, catches the fault, saves observed registers, and compares them against expected poisoned values.

## Dependencies
Uses setjmp/signal/ucontext, mmap/process APIs, `utils.h`, and architecture register support.

## Integration Points
Part of mm selftests but strongly tied to low-level register integrity, sharing concerns with `large_vm_gpr_corruption.c` and `reg.S`.

## Risks
Fault address representation differs between ABI modes, reflected in conditional `BAD_FUNC` handling. Signal recovery must avoid clobbering the registers being diagnosed.

## Test/Build Signals
Pass means the wild branch fault occurred as expected and checked registers retained the poison values across the exception path.
