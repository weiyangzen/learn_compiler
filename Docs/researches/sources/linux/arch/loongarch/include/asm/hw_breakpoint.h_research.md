# Research: sources/linux/arch/loongarch/include/asm/hw_breakpoint.h

## Purpose
Defines the LoongArch-side contract for hardware breakpoint/watchpoint state. The file comment highlights copyright (c) 2022-2023 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: LOONGARCH_BREAKPOINT_EXECUTE, LOONGARCH_BREAKPOINT_LOAD, LOONGARCH_BREAKPOINT_STORE, LOONGARCH_BREAKPOINT_LEN_1, LOONGARCH_BREAKPOINT_LEN_2, LOONGARCH_BREAKPOINT_LEN_4, LOONGARCH_BREAKPOINT_LEN_8, LOONGARCH_MAX_BRP, LOONGARCH_MAX_WRP, CSR_CFG_ADDR
- structs: arch_hw_breakpoint_ctrl, arch_hw_breakpoint, task_struct, notifier_block, perf_event, perf_event_attr
- functions/hooks: encode_ctrl_reg, decode_ctrl_reg, ptrace_hw_copy_thread, hw_breakpoint_thread_switch, get_num_brps, get_num_wrps, csr_write64, arch_bp_generic_fields, arch_check_bp_in_kernelspace, hw_breakpoint_arch_parse

## Control Flow
Control flow is mostly inline or deferred through helper declarations such as encode_ctrl_reg, decode_ctrl_reg, ptrace_hw_copy_thread, hw_breakpoint_thread_switch, get_num_brps, get_num_wrps. The header defines the sequencing rules and leaves the heavyweight implementation to architecture C or assembly code.

## Dependencies
- includes: <asm/loongarch.h>
- configuration toggles referenced directly: CONFIG_HAVE_HW_BREAKPOINT
- externally provided symbols: arch_bp_generic_fields, arch_check_bp_in_kernelspace, hw_breakpoint_arch_parse, hw_breakpoint_exceptions_notify, arch_install_hw_breakpoint, arch_uninstall_hw_breakpoint, hw_breakpoint_slots, hw_breakpoint_pmu_read, ptrace_hw_copy_thread, hw_breakpoint_thread_switch

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
Build coverage depends on configuration such as CONFIG_HAVE_HW_BREAKPOINT. The practical signal is that LoongArch kernels compile cleanly with those options on and the related runtime path executes without architecture-specific warnings.
