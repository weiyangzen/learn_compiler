# Research: sources/linux/arch/loongarch/include/asm/ftrace.h

## Purpose
Defines the LoongArch-side contract for ftrace patching ABI. The file comment highlights copyright (c) 2022 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: FTRACE_PLT_IDX, FTRACE_REGS_PLT_IDX, NR_FTRACE_PLTS, MCOUNT_INSN_SIZE, mcount, ARCH_SUPPORTS_FTRACE_OPS, ftrace_init_nop, ftrace_regs_get_frame_pointer, ftrace_graph_func, arch_ftrace_set_direct_caller
- structs: dyn_ftrace, dyn_arch_ftrace, ftrace_ops
- functions/hooks: ftrace_call_adjust, ftrace_regs_set_instruction_pointer, ftrace_regs_get_return_address, __arch_ftrace_set_direct_caller, _mcount, prepare_ftrace_return, ftrace_init_nop, instruction_pointer_set, ftrace_graph_func

## Control Flow
Control flow is mostly inline or deferred through helper declarations such as ftrace_call_adjust, ftrace_regs_set_instruction_pointer, ftrace_regs_get_return_address, __arch_ftrace_set_direct_caller, _mcount, prepare_ftrace_return. The header defines the sequencing rules and leaves the heavyweight implementation to architecture C or assembly code.

## Dependencies
- includes: <linux/ftrace_regs.h>
- configuration toggles referenced directly: CONFIG_FUNCTION_TRACER, CONFIG_DYNAMIC_FTRACE, CONFIG_HAVE_DYNAMIC_FTRACE_WITH_ARGS, CONFIG_DYNAMIC_FTRACE_WITH_DIRECT_CALLS
- externally provided symbols: _mcount, prepare_ftrace_return

## Integration Points
Integrated by kernel observability and debug features. Tracing, probes, breakpoints, and BUG/WARN handling all patch or interpret LoongArch instructions through this header.

## Risks
Instruction encodings and patch sites are architecture-specific. A small constant or field error can turn a legitimate patch or trap into invalid control flow.

## Test/Build Signals
Build coverage depends on configuration such as CONFIG_FUNCTION_TRACER, CONFIG_DYNAMIC_FTRACE, CONFIG_HAVE_DYNAMIC_FTRACE_WITH_ARGS, CONFIG_DYNAMIC_FTRACE_WITH_DIRECT_CALLS. The practical signal is that LoongArch kernels compile cleanly with those options on and the related runtime path executes without architecture-specific warnings.
