# Research: sources/linux/tools/arch/riscv/include/uapi/asm/unistd.h

## Purpose
This UAPI header selects RISC-V generic syscall options and defines the RISC-V-specific instruction-cache flush syscall.

## Important APIs/Data Structures
- Under `__LP64__`, defines `__ARCH_WANT_NEW_STAT` and `__ARCH_WANT_SET_GET_RLIMIT`.
- Includes `<asm-generic/unistd.h>`.
- Defines `__NR_riscv_flush_icache` as `__NR_arch_specific_syscall + 15` if not already defined.
- Emits `__SYSCALL(__NR_riscv_flush_icache, sys_riscv_flush_icache)`.

## Control Flow
There is no direct runtime control flow. Preprocessing selects optional generic syscalls and appends the architecture-specific flush-icache syscall entry through the `__SYSCALL` expansion mechanism.

## Dependencies
It depends on generic syscall definitions, `__NR_arch_specific_syscall`, and the includer-provided `__SYSCALL` macro when generating declarations or tables.

## Integration Points
Syscall number headers, libc/kernel ABI mirrors, perf/trace syscall decoders, and JIT runtimes use this to find `riscv_flush_icache`.

## Risks
The flush-icache syscall exists because userspace `fence.i` cannot guarantee cross-hart instruction cache coherence under Linux scheduling. Removing or renumbering it would break JIT and runtime code.

## Test/Build Signals
Signals include successful syscall header generation, presence of `__NR_riscv_flush_icache`, and runtime tests where generated code becomes visible after invoking the syscall.
