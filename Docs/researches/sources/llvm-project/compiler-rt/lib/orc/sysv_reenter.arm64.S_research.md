# Research: sources/llvm-project/compiler-rt/lib/orc/sysv_reenter.arm64.S

## Purpose

`sysv_reenter.arm64.S` implements the AArch64 SysV lazy-reentry trampoline for ORC stubs. It preserves register state, asks the generic resolver for the target implementation, restores state, and transfers control directly to the resolved function.

## Important APIs and Data Structures

The exported symbol is `__orc_rt_sysv_reenter` on arm64/AArch64. It calls `__orc_rt_resolve` on non-Apple targets or `___orc_rt_resolve` on Apple targets.

## Control Flow

The trampoline saves GPRs and vector registers on the stack, computes the calling stub address by subtracting 8 from the link register, calls the resolver with that address, stores the returned target in `x17`, restores all saved registers, and returns to `x17` rather than back to the stub.

## Dependencies

The file depends on AArch64 assembly, `builtins/assembly.h`, the generated stub layout assumption, and the resolver implemented in `resolve.cpp`.

## Integration Points

JITed lazy-call stubs branch here on first entry. The resolver dispatches to the JIT controller, and this trampoline completes the transition to the materialized implementation.

## Risks

The `x30 - 8` adjustment assumes a specific arm64 reentry-stub encoding. Register save/restore must be complete enough to make first-call lazy binding transparent. Symbol spelling differs for Apple and non-Apple object formats.

## Test and Build Signals

Build signals are successful assembly on AArch64 targets. Runtime signals include first calls through lazy stubs reaching resolved implementations with original argument registers intact.
