# Research: sources/linux/arch/x86/include/asm/user.h

## Purpose
Defines the x86 cross-ABI user-register and extended-xstate export structures used by ptrace and core-dump note generation.

## Important APIs/Data Structures
The file includes either `asm/user_32.h` or `asm/user_64.h` for the base `struct user` ABI, then adds `struct user_ymmh_regs`, `struct user_xstate_header`, and `struct user_xstateregs`. The `USER_XSTATE_FX_SW_WORDS` and `USER_XSTATE_XCR0_WORD` constants define the software-reserved XSAVE words used in exported xstate images.

## Control Flow
There is no runtime control flow here; the structures define how kernel code serializes architectural register state for ptrace and ELF core notes. The comments specify that userspace determines the needed `user_xstateregs` size via `cpuid(0xd,0).ebx` and must update `header.xfeatures` when modifying xstate through ptrace.

## Dependencies
It depends on the selected base user ABI header and `asm/types.h`. Semantically it depends on XSAVE/XCR0 layout and on ptrace/core-dump code honoring the documented software-reserved words.

## Integration Points
Ptrace register access, core-dump generation, debuggers, and crash analyzers all integrate through these exported layouts. It is the bridge between kernel internal FPU/xstate handling and a stable userspace-visible serialization format.

## Risks
This header encodes an ABI, so field order and size are effectively frozen. The comments also highlight a subtle correctness requirement: userspace modifying xstate through ptrace must keep `header.xfeatures` synchronized with the actual data payload or consumers will misinterpret which states are valid.

## Test/Build Signals
Build success mainly shows the base user ABI headers are available. Runtime validation comes from ptrace GET/SET xstate operations, core-file note parsing in debuggers, and matching the exported structure size to CPUID-reported XSAVE state requirements.
