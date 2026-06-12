# Research: sources/linux/arch/arm64/include/asm/exec.h

## Purpose
Publishes the arm64 stack-alignment hook used during exec-related setup.

## Important APIs/Data Structures
- Functions and entry points: `arch_align_stack`.
- Important macros/constants: `__ASM_EXEC_H`.

## Control Flow
No local control flow; callers invoke `arch_align_stack()` elsewhere.

## Dependencies
- Direct header dependencies: `<linux/sched.h>`.

## Integration Points
Used by exec and task-startup paths that need an architecture-approved initial stack pointer.

## Risks
Although small, stack alignment rules are ABI-visible and can break userspace startup if changed incorrectly.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target.
