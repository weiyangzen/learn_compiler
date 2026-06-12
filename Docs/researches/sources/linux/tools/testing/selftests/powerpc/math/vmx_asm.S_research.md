# Research: sources/linux/tools/testing/selftests/powerpc/math/vmx_asm.S

## Purpose
Implements VMX/Altivec register load, compare, syscall, signal, and preemption helper routines for the math selftests.

## Important APIs/Data Structures
Provides assembly entries such as `check_vmx` and other VMX stress helpers, using `PUSH_VMX`/`POP_VMX`, `lvx`, `vcmpequd`, `vand`, and related vector instructions.

## Control Flow
C tests prepare vector buffers, assembly loads VMX registers, a transition such as syscall/signal/preemption occurs, and `check_vmx` compares every tested vector register against expected data before returning status.

## Dependencies
Includes `basic_asm.h` and `vmx_asm.h`. Requires Altivec assembler support and runtime VMX availability.

## Integration Points
Linked into `vmx_syscall`, `vmx_preempt`, and `vmx_signal`; it is the low-level state oracle for those tests.

## Risks
VMX state is large and ABI-sensitive. Missing save/restore around helper code can corrupt caller state, and unsupported CPUs need C-side skip checks before executing VMX instructions.

## Test/Build Signals
Successful assembly with `-maltivec` and runtime vector comparisons passing across kernel transitions are the key signals.
