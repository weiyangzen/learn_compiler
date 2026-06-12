# Research: sources/linux/tools/testing/selftests/powerpc/include/vmx_asm.h

## Purpose
Provides assembly macros to save and restore the volatile VMX/Altivec vector register set used by selftests that deliberately clobber vector state.

## Important APIs/Data Structures
Defines `PUSH_VMX(pos, reg)` and `POP_VMX(pos, reg)`. The macros use a caller-provided base/position and scratch register to store or load vector registers with `stvx`/`lvx` while advancing by 16-byte slots.

## Control Flow
Assembly callers reserve stack or buffer space, invoke `PUSH_VMX` before destructive vector work, run the test sequence, then invoke `POP_VMX` to restore vector state before returning to C or the harness.

## Dependencies
Includes `basic_asm.h` for common stack/register assembly helpers. It depends on VMX instructions and a PowerPC assembler configured for Altivec-capable targets.

## Integration Points
Used by VMX assembly test helpers under `math/` to preserve caller context and to build deterministic check/preemption routines around vector registers.

## Risks
The macros assume correct alignment, enough backing storage, and VMX availability. A wrong base register or insufficient frame size can corrupt caller state or trigger illegal instruction faults on unsupported CPUs.

## Test/Build Signals
Build signal is successful assembly with `-maltivec`. Runtime signal is that VMX tests can save, clobber, compare, and restore registers without corrupting surrounding C execution.
