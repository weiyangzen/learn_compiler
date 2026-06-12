# Research: sources/linux/tools/testing/selftests/powerpc/include/basic_asm.h

## Purpose
Provides foundational PowerPC assembly macros for selftest assembly helpers, including register-size abstraction and stack frame layout.

## Important APIs/Data Structures
Defines `PPC_LL`, `PPC_STL`, `PPC_STLU`, `LOAD_REG_IMMEDIATE`, ABI-specific stack frame constants, `STACK_FRAME_PARAM`, `STACK_FRAME_LOCAL`, `PUSH_BASIC_STACK`, and `POP_BASIC_STACK`.

## Control Flow
No runtime control flow; macros expand into assembly instructions and offsets in assembly sources.

## Dependencies
Depends on `<ppc-asm.h>` and `<asm/unistd.h>` for assembler conventions and syscall numbers.

## Integration Points
Included by other PowerPC assembly helper headers and assembly tests that need ABI-neutral stack setup.

## Risks
Incorrect ABI constants corrupt stack frames or parameter access. 32-bit and 64-bit ABIs need distinct paths to stay correct.

## Test/Build Signals
Build success of assembly consumers is the primary signal; runtime crashes often trace to bad stack macros.
