# Research: sources/linux/tools/testing/selftests/powerpc/math/Makefile

## Purpose
Builds the PowerPC math selftests covering FPU, VMX, VSX, denormal handling, preemption, signal delivery, syscall preservation, and MMA availability.

## Important APIs/Data Structures
Defines `TEST_GEN_PROGS` for `fpu_syscall`, `fpu_preempt`, `fpu_signal`, `fpu_denormal`, `vmx_syscall`, `vmx_preempt`, `vmx_signal`, `vsx_preempt`, and `mma`. Adds common harness dependency and per-target assembly dependencies.

## Control Flow
The kselftest make flow includes `../../lib.mk` and `../flags.mk`, compiles each generated program with `-O2 -g -pthread -m64 -maltivec`, and links C tests with the matching assembly helpers.

## Dependencies
Depends on the parent kselftest make infrastructure, PowerPC flags, `../harness.c`, and local assembly files such as `fpu_asm.S`, `vmx_asm.S`, `vsx_asm.S`, and `mma.S`.

## Integration Points
Serves as the build entry for the math directory and exposes generated binaries to the broader PowerPC selftest runner.

## Risks
Compiler or assembler lacking `-m64`/Altivec support will fail the build. Missing assembly prerequisites break only the associated tests, so dependency declarations need to remain aligned with source changes.

## Test/Build Signals
Successful `make` in this directory produces all listed generated programs. Runtime signal is each binary reporting through the harness with pass, fail, or skip based on hardware support.
