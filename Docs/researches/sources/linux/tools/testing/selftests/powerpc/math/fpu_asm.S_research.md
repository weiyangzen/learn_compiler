# Research: sources/linux/tools/testing/selftests/powerpc/math/fpu_asm.S

## Purpose
Implements FPU register test helpers that load, compare, and stress floating-point registers across syscalls, signals, and preemption.

## Important APIs/Data Structures
Provides assembly routines including `check_fpu` and companion helpers used by C tests. They use `lfd`, floating comparisons, and return status values indicating whether register contents match the expected double array.

## Control Flow
The C test prepares an expected double buffer, assembly loads values into FPU registers, a kernel transition or interrupting condition is forced, and `check_fpu` walks registers comparing them against the buffer before returning pass/fail.

## Dependencies
Includes `basic_asm.h` and `fpu_asm.h`. Requires PowerPC floating-point instruction support and the math Makefile assembly linkage.

## Integration Points
Linked into `fpu_syscall`, `fpu_preempt`, `fpu_signal`, and denormal tests as the architecture-specific state checker.

## Risks
Floating-point compare semantics can be sensitive to NaN/denormal values and FPSCR state. The routines also assume a 64-bit ABI and correct C-side buffer alignment.

## Test/Build Signals
Build success confirms assembler support. Runtime success means FPU state survives the tested transition and the assembly checker can identify mismatched registers.
