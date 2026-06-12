# Research: sources/linux/arch/xtensa/include/uapi/asm/ptrace.h

## Purpose
- Defines the userspace ptrace register-number ABI and the flat `user_pt_regs` view exposed to tracers.

## Important APIs/Data Structures
- Register IDs such as `REG_A_BASE`, `REG_AR_BASE`, `REG_PC`, `REG_PS`, `REG_WB`, `REG_WS`, and `SYSCALL_NR`.
- Xtensa ptrace request numbers including `PTRACE_GETREGS`, `PTRACE_SETXTREGS`, and hardware-breakpoint operations.
- `struct user_pt_regs` with fixed 32-bit register slots and a 64-entry `a[]` array.

## Control Flow
- This header is pure ABI declaration; kernel ptrace code translates between the internal saved frame and this userspace-visible flattened register map.

## Dependencies
- Depends on `linux/types.h` only.

## Integration Points
- Consumed by debuggers, strace-like tools, and kernel `ptrace.c` translation code.

## Risks
- Ptrace ABI changes are extremely visible to tooling and core-dump readers; even reserved-field layout drift can be disruptive.

## Test/Build Signals
- Build signal is successful debugger or tracing-tool compilation against exported headers.
- Runtime signals are correct register reads/writes via ptrace and coherent core note layout.
