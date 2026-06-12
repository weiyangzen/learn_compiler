# Research: sources/linux/arch/riscv/include/asm/vector.h

## Purpose
Defines RISC-V vector-state management helpers, per-task vector save/restore rules, and vendor-specific handling for standard and T-Head vector CSRs.

## Important APIs/Data Structures
- Callable helpers and entry points include `riscv_v_setup_vsize`, `insn_is_vector`, `riscv_v_first_use_handler`, `kernel_vector_begin`, `kernel_vector_end`, `get_cpu_vector_context`.
- Key types or ABI containers include `struct pt_regs`, `struct task_struct`, `struct __riscv_v_ext_state`.
- Notable constants or macros include `__ASM_RISCV_VECTOR_H`, `__riscv_v_vstate_or`, `__riscv_v_vstate_check`, `riscv_preempt_v_clear_dirty`, `riscv_preempt_v_set_restore`, `riscv_v_vsize`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `riscv_v_setup_vsize`, `insn_is_vector`, `riscv_v_first_use_handler`, `kernel_vector_begin`, `kernel_vector_end`, `get_cpu_vector_context` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_RISCV_ISA_V`, `CONFIG_RISCV_ISA_XTHEADVECTOR`, `CONFIG_RISCV_ISA_V_PREEMPTIVE` select variants.

## Dependencies
- Explicit includes: `linux/types.h`, `uapi/asm-generic/errno.h`, `linux/stringify.h`, `linux/sched.h`, `linux/sched/task_stack.h`, `asm/ptrace.h`, `asm/cpufeature.h`, `asm/csr.h`, `asm/asm.h`, `asm/vendorid_list.h`.
- Compile-time behavior is gated by `CONFIG_RISCV_ISA_V`, `CONFIG_RISCV_ISA_XTHEADVECTOR`, `CONFIG_RISCV_ISA_V_PREEMPTIVE`.

## Integration Points
Integrated with trap entry/exit, syscall dispatch, ptrace, task switching, or probe infrastructure depending on the specific header. These definitions are typically pulled into hot paths rather than wrapped behind a separate library boundary.

## Risks
This file influences hot execution paths such as task state, syscalls, signal handling, probing, or context switching. Small ABI or ordering mistakes can produce crashes that are hard to localize.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_RISCV_ISA_V`, `CONFIG_RISCV_ISA_XTHEADVECTOR`, `CONFIG_RISCV_ISA_V_PREEMPTIVE` is enabled and the corresponding RISC-V code paths are compiled or exercised.
