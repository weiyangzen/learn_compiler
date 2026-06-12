# Research: sources/linux/arch/mips/kernel/ftrace.c

## Purpose
This file implements MIPS-specific runtime text patching for `ftrace`, function-graph tracing, and syscall tracing. Its job is to encode branch/call instructions, patch callsites safely, and redirect return addresses for graph tracing without relying on `stop_machine()`.

## Important APIs/Data Structures
- `arch_ftrace_update_code()`, `ftrace_make_nop()`, `ftrace_make_call()`, and `ftrace_update_ftrace_func()` are the core dynamic patching entry points.
- `insn_jal_ftrace_caller`, `insn_la_mcount[]`, and `insn_j_ftrace_graph_caller` cache prebuilt machine instructions.
- `prepare_ftrace_return()` rewrites the caller's saved return address to `return_to_handler`.
- Helpers such as `safe_store_code`, `safe_load_code`, `safe_load_stack`, and `flush_icache_range()` enforce safe patching and instruction visibility.

## Control Flow
- `ftrace_dyn_arch_init()` pre-encodes architecture-specific instructions and patches `_mcount`'s initial branch so the real tracing path executes.
- Enabling or disabling a site routes through `ftrace_make_call()` or `ftrace_make_nop()`, which choose direct kernel-space patching or module-compatible long-call sequences.
- Function-graph tracing uses `prepare_ftrace_return()` to locate the true parent return slot, replace it with `return_to_handler`, and register the frame via `function_graph_enter()`.
- `arch_syscall_addr()` maps ftrace syscall numbers onto the correct MIPS syscall table for O32, N32, or 64-bit ABIs.

## Dependencies
- Depends on `asm/uasm.h` for instruction emission, `asm/cacheflush.h` for icache maintenance, and `asm/syscall.h`/`asm/unistd.h` for syscall table mapping.
- Shares ABI details with `mcount.S`, especially `MCOUNT_OFFSET_INSNS`, `_mcount`, `ftrace_call`, `ftrace_graph_call`, and `return_to_handler`.
- Uses generic kernel tracing infrastructure from `<linux/ftrace.h>`.

## Integration Points
- Runtime-patches kernel text and module text, so it sits between generic ftrace core and MIPS instruction encoding.
- Function-graph integration depends on `function_graph_enter()`, `ftrace_graph_stop()`, and the assembly return trampoline in `mcount.S`.
- Syscall tracing integration depends on the MIPS syscall tables selected by kernel ABI configuration.

## Risks
- The file patches live executable text; wrong instruction encoding or icache handling can crash immediately or create nondeterministic tracing failures.
- Parent-return discovery for older GCC calling conventions is heuristic and stack-layout-sensitive.
- Module tracing only works when `_mcount` fits compat-space assumptions; unsupported addresses intentionally fail with `-EFAULT`.

## Test/Build Signals
- Controlled by `CONFIG_DYNAMIC_FTRACE`, `CONFIG_FUNCTION_GRAPH_TRACER`, and `CONFIG_FTRACE_SYSCALLS`.
- Good runtime signals are successful enable/disable of function tracing, graph tracing return rewriting, and syscall trace attachment across the configured ABI sets.
- Build sanity also depends on alignment with `mcount.S` symbols and instruction-count constants.
