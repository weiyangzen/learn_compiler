# Research: sources/linux/arch/riscv/kernel/compat_syscall_table.c

## Purpose
Builds the 32-bit compatibility syscall dispatch table for RISC-V and declares the compat syscall entrypoints generated from the shared 32-bit syscall list.

## Important APIs/Data Structures
- `compat_sys_call_table[__NR_syscalls]` is the core exported table.
- Macro layering with `__SYSCALL_COMPAT`, `__SYSCALL_WITH_COMPAT`, and `__SYSCALL` remaps the generic syscall table include to compat handlers.
- Declares `compat_sys_rt_sigreturn()` explicitly for table population.

## Control Flow
There is no runtime branching in this file. At compile time it includes `asm/syscall_table_32.h` twice: once to emit handler prototypes, then again to populate the function-pointer table while defaulting unspecified entries to `__riscv_sys_ni_syscall`.

## Dependencies
Depends on generic compat/syscall headers, asm-generic syscall number definitions, and the architecture 32-bit syscall table include.

## Integration Points
Connects the architecture syscall entry path to 32-bit compat handlers such as the signal-return path implemented in `compat_signal.c`.

## Risks
- Table correctness depends entirely on the included syscall list and matching handler names.
- A mismatch between declared compat handlers and actual implementations breaks dispatch at runtime.

## Test/Build Signals
- Build-time generation through `asm/syscall_table_32.h` is the main signal.
- The `[0 ... __NR_syscalls - 1] = __riscv_sys_ni_syscall` initializer provides a safe fallback for missing mappings.
