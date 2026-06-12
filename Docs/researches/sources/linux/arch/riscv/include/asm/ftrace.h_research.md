# Research: sources/linux/arch/riscv/include/asm/ftrace.h

## Purpose
This header provides debugging, tracing, and trap support for the RISC-V Linux port, with its visible interface centered on `arch_trace_is_compat_syscall`, `arch_syscall_match_sym_name`, `ftrace_regs_get_instruction_pointer`, `ftrace_regs_set_instruction_pointer`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `arch_trace_is_compat_syscall`, `arch_syscall_match_sym_name`, `ftrace_regs_get_instruction_pointer`, `ftrace_regs_set_instruction_pointer`, `ftrace_regs_get_stack_pointer`, `ftrace_regs_get_frame_pointer`, `ftrace_regs_get_argument`, `ftrace_regs_get_return_value`, `ftrace_regs_get_return_address`, `ftrace_regs_set_return_value`.
- Important data shapes include structs `struct pt_regs`, `struct dyn_arch_ftrace`, `struct dyn_ftrace`, `struct module`, `struct ftrace_ops`, `struct ftrace_regs`, `struct __arch_ftrace_regs`.
- Notable macros/constants: `_ASM_RISCV_FTRACE_H`, `HAVE_FUNCTION_GRAPH_FP_TEST`, `ARCH_SUPPORTS_FTRACE_OPS`, `ftrace_return_address`, `ftrace_get_symaddr`, `ARCH_TRACE_IGNORE_COMPAT_SYSCALLS`, `ARCH_HAS_SYSCALL_MATCH_SYM_NAME`, `MCOUNT_ADDR`, `JALR_SIGN_MASK`, `JALR_OFFSET_MASK`, `AUIPC_OFFSET_MASK`, `AUIPC_PAD`.

## Control Flow
This file exposes behavior through helpers such as `arch_trace_is_compat_syscall`, `arch_syscall_match_sym_name`, `ftrace_regs_get_instruction_pointer`, `ftrace_regs_set_instruction_pointer`, `ftrace_regs_get_stack_pointer`, `ftrace_regs_get_frame_pointer`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _ASM_RISCV_FTRACE_H, if  defined(CONFIG_FUNCTION_GRAPH_TRACER) && defined(CONFIG_FRAME_POINTER), ifndef  __ASSEMBLER__, ifdef  CONFIG_DYNAMIC_FTRACE, ifndef  __ASSEMBLER__, ifdef  CONFIG_DYNAMIC_FTRACE_WITH_ARGS.

## Dependencies
- There are no direct includes in this file, so its dependencies are mostly the preprocessor, build system, and consumers that expect the header name to exist.
- Important build-time gates: `CONFIG_FUNCTION_GRAPH_TRACER`, `CONFIG_FRAME_POINTER`, `CONFIG_DYNAMIC_FTRACE`, `CONFIG_DYNAMIC_FTRACE_WITH_ARGS`, `CONFIG_DYNAMIC_FTRACE_WITH_DIRECT_CALLS`, `CONFIG_CC_IS_CLANG`.

## Integration Points
Integration happens through callers of `arch_trace_is_compat_syscall`, `arch_syscall_match_sym_name`, `ftrace_regs_get_instruction_pointer`, `ftrace_regs_set_instruction_pointer`, `ftrace_regs_get_stack_pointer`; type contracts like `struct pt_regs`, `struct dyn_arch_ftrace`, `struct dyn_ftrace`, `struct module`, `struct ftrace_ops`. In practice this places the file inside the RISC-V debugging, tracing, and trap support layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_FUNCTION_GRAPH_TRACER`, `CONFIG_FRAME_POINTER`, `CONFIG_DYNAMIC_FTRACE`, `CONFIG_DYNAMIC_FTRACE_WITH_ARGS`, `CONFIG_DYNAMIC_FTRACE_WITH_DIRECT_CALLS`, `CONFIG_CC_IS_CLANG`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `arch_trace_is_compat_syscall`, `arch_syscall_match_sym_name`, `ftrace_regs_get_instruction_pointer`, `ftrace_regs_set_instruction_pointer`, `ftrace_regs_get_stack_pointer`, `ftrace_regs_get_frame_pointer`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
