# Research: sources/linux/arch/powerpc/include/asm/ftrace.h

## Purpose
Supplies PowerPC-specific tracing metadata, register accessors, and per-CPU toggles for the Linux ftrace subsystem. It adapts generic tracing infrastructure to PPC calling conventions and PACA state.

## Important APIs/Data Structures
- `MCOUNT_ADDR`, `MCOUNT_INSN_SIZE`, and `FTRACE_MCOUNT_MAX_OFFSET` describe the instrumented call site.
- `struct dyn_arch_ftrace` optionally stores an out-of-line stub pointer.
- `arch_ftrace_get_regs()`, `ftrace_regs_get_return_value()`, `ftrace_regs_set_instruction_pointer()`, and related helpers translate `ftrace_regs` into PPC register semantics.
- `this_cpu_{disable,enable,set,get}_ftrace_enabled()` control the PACA `ftrace_enabled` byte on PPC64.
- `struct ftrace_ool_stub` describes out-of-line trampolines when enabled.

## Control Flow
- Instrumented functions branch to `_mcount` or patchable trampolines.
- Dynamic-ftrace paths inspect or modify PPC register state through the inline accessors.
- Direct-call support uses `arch_ftrace_set_direct_caller()` to stash the direct target in `orig_gpr3`, allowing the trampoline to order direct calls after other ftrace ops.

## Dependencies
- Depends on generic ftrace types, `pt_regs`, and PPC64 PACA layout.
- Some behavior is gated by `CONFIG_FUNCTION_TRACER`, `CONFIG_DYNAMIC_FTRACE_WITH_ARGS`, `CONFIG_PPC_FTRACE_OUT_OF_LINE`, and related tracing configs.

## Integration Points
- Used by function tracing, graph tracing, syscall tracing name matching, and perf register collection.
- PPC64 interrupt/NMI code also cares about the PACA `ftrace_enabled` state.

## Risks
- Tracing code is extremely ABI-sensitive; wrong register interpretation causes hard-to-debug crashes.
- Out-of-line and direct-call modes add more patching surfaces and ordering constraints.
- PACA-based enable flags must remain coherent during interrupt and NMI transitions.

## Test/Build Signals
- Config guards provide broad compile-time coverage across tracing feature sets.
- Runtime validation depends on ftrace self-tests, function graph tracing, and direct-call instrumentation on PPC64.
