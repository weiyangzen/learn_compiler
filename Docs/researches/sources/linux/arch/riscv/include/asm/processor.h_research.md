# Research: sources/linux/arch/riscv/include/asm/processor.h

## Purpose
Defines task CPU state for RISC-V, mmap window geometry, vector/FPU task fields, prefetch alternatives, and processor-discovery helper prototypes.

## Important APIs/Data Structures
- Callable helpers and entry points include `arch_thread_struct_whitelist`, `prefetch`, `prefetchw`, `start_thread`, `__get_wchan`, `wait_for_interrupt`.
- Key types or ABI containers include `struct task_struct`, `struct pt_regs`, `struct thread_struct`, `struct __riscv_d_ext_state`, `struct __riscv_v_ext_state`, `struct device_node`.
- Notable constants or macros include `_ASM_RISCV_PROCESSOR_H`, `arch_get_mmap_end`, `arch_get_mmap_base`, `DEFAULT_MAP_WINDOW`, `STACK_TOP_MAX`, `STACK_ALIGN`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `arch_thread_struct_whitelist`, `prefetch`, `prefetchw`, `start_thread`, `__get_wchan`, `wait_for_interrupt` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_64BIT`, `CONFIG_MMU`, `CONFIG_SMP`, `CONFIG_RISCV_ISA_ZICBOP`, `CONFIG_RISCV_ISA_V` select variants.

## Dependencies
- Explicit includes: `linux/const.h`, `linux/cache.h`, `linux/prctl.h`, `vdso/processor.h`, `asm/ptrace.h`, `asm/insn-def.h`, `asm/alternative-macros.h`, `asm/hwcap.h`, `asm/usercfi.h`.
- Compile-time behavior is gated by `CONFIG_64BIT`, `CONFIG_MMU`, `CONFIG_SMP`, `CONFIG_RISCV_ISA_ZICBOP`, `CONFIG_RISCV_ISA_V`, `CONFIG_RISCV_ISA_SUPM`.

## Integration Points
Integrated with trap entry/exit, syscall dispatch, ptrace, task switching, or probe infrastructure depending on the specific header. These definitions are typically pulled into hot paths rather than wrapped behind a separate library boundary.

## Risks
This file influences hot execution paths such as task state, syscalls, signal handling, probing, or context switching. Small ABI or ordering mistakes can produce crashes that are hard to localize.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_64BIT`, `CONFIG_MMU`, `CONFIG_SMP`, `CONFIG_RISCV_ISA_ZICBOP`, `CONFIG_RISCV_ISA_V`, `CONFIG_RISCV_ISA_SUPM` is enabled and the corresponding RISC-V code paths are compiled or exercised.
