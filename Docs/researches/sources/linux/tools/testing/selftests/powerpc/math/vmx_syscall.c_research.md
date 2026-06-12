# Research: sources/linux/tools/testing/selftests/powerpc/math/vmx_syscall.c

## Purpose
Checks that syscall entry/exit preserves VMX/Altivec user register state.

## Important APIs/Data Structures
Defines `vmx_syscall()`, `test_vmx_syscall()`, and `main()`, using Altivec types and utility harness helpers.

## Control Flow
The test loads known VMX register contents, performs syscall transitions, and invokes assembly comparison logic to detect any register corruption.

## Dependencies
Includes `<altivec.h>`, process/time/syscall headers, `utils.h`, and links with `vmx_asm.S`.

## Integration Points
Covers the syscall boundary for VMX state and complements preemption/signal VMX tests in the math suite.

## Risks
The selected syscall path must actually cross into the kernel and return normally. Executing Altivec code before feature checks can fail on unsupported machines.

## Test/Build Signals
Build signal is `vmx_syscall`; runtime pass means VMX state survived the tested syscall workload.
