# Research: sources/linux/arch/x86/include/asm/ftrace.h

## Purpose
Defines x86-specific function-tracing contracts: fentry sizing, ENDBR-aware symbol adjustment, register extraction/filling, direct-call metadata, and syscall-name matching helpers.

## Important APIs/Data Structures
- Exported or inline routines: `__fentry__`, `set_ftrace_ops_ro`, `in_32bit_syscall`
- Key data structures: structs `ftrace_ops`, `dyn_arch_ftrace`.
- Important macros/constants: `_ASM_X86_FTRACE_H`, `MCOUNT_INSN_SIZE`, `ARCH_SUPPORTS_FTRACE_OPS`, `ftrace_get_symaddr`, `arch_ftrace_partial_regs`, `arch_ftrace_fill_perf_regs`, `ftrace_regs_set_instruction_pointer`, `ftrace_graph_func`, `FTRACE_GRAPH_TRAMP_ADDR`, `arch_ftrace_set_direct_caller`, `ARCH_HAS_SYSCALL_MATCH_SYM_NAME`, `ARCH_TRACE_IGNORE_COMPAT_SYSCALLS`

## Control Flow
At build time the header constrains fentry support; at runtime helpers normalize symbol addresses, expose saved regs to tracing callbacks, mark direct-call sites via `orig_ax`, and optionally suppress compat-syscall tracing.

## Dependencies
- Direct includes: `<asm/ptrace.h>`, `<linux/ftrace_regs.h>`, `<linux/compat.h>`.
- Build signal from the file itself: approximately 164 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Sits under the generic ftrace core, dynamic ftrace trampolines, perf register capture, graph tracing, direct-call tracing, and syscall-trace filtering.

## Risks
Tracing hooks are hot-path and architecture-sensitive. Wrong instruction sizing, ENDBR handling, or pt_regs conventions will misplace probes or corrupt traced call stacks.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
