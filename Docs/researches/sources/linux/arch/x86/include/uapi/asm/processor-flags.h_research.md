# Research: sources/linux/arch/x86/include/uapi/asm/processor-flags.h

## Purpose
Collects the x86 UAPI definitions for architectural flag and control-register bits, including EFLAGS and CR0/CR3/CR4 encodings.

## Important APIs/Data Structures
The header defines many constants, including `X86_EFLAGS_*`, `X86_CR0_*`, `X86_CR3_*`, `X86_CR4_*`, `X86_CR8_TPR`, Cyrix-specific register numbers, and `CR0_STATE`.

## Control Flow
No code is present. Kernel and userspace low-level tools use these masks to compose, inspect, or document architectural state in ptrace, vm86, virtualization, and debugging contexts.

## Dependencies
Includes `linux/const.h` for typed bit macros.

## Integration Points
A shared bit-definition source for ptrace headers, vm86 interfaces, debuggers, hypervisors, and instruction-emulation tooling.

## Risks
Incorrect bit values would cascade into many subsystems. Control-register and EFLAGS masks are foundational and must stay aligned with hardware architecture manuals.

## Test/Build Signals
Build signal is broad include reuse across x86 UAPI. Runtime signal is indirect: correct interpretation of flags and control registers in ptrace, vm86, and virtualization paths.
