# Research: sources/linux/include/linux/fpu.h

## Purpose
This header is the generic include point for kernel FPU support. It enforces the rule that floating-point code must be compiled in dedicated compilation units and then includes the architecture-specific FPU API.

## Important APIs/Data Structures
- The header emits a preprocessor error if `_LINUX_FPU_COMPILATION_UNIT` is already defined, directing users to the floating-point core API documentation.
- It includes `<asm/fpu.h>`, where the architecture-specific FPU save/restore and begin/end APIs are expected to live.

## Control Flow
Normal kernel code includes `linux/fpu.h` only when it needs the architecture FPU interface. The include guard prevents duplicate inclusion. Build-time enforcement catches code that attempts to include the generic header from a file marked as an FPU compilation unit.

## Dependencies
The only direct dependency is the architecture-provided `asm/fpu.h`. The behavior and available functions are architecture-specific and intentionally not declared in this generic wrapper.

## Integration Points
It connects generic kernel code to per-architecture FPU management while preserving the kernel rule that FPU-using code is isolated and carefully bracketed.

## Risks
Including this header does not make arbitrary floating-point operations safe. Misplaced FPU code can corrupt task FPU state, break preemption assumptions, or fail builds due to the guard macro. Portability depends on each architecture's `asm/fpu.h` contract.

## Test/Build Signals
The primary signal is compilation: normal users should include the architecture API successfully, while FPU compilation units defining `_LINUX_FPU_COMPILATION_UNIT` should fail with the explicit error. Runtime validation belongs to architecture-specific FPU begin/end users.
