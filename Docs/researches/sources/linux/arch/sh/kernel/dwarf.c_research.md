# Research: sources/linux/arch/sh/kernel/dwarf.c

## Purpose
DWARF-based stack unwinder for SH. It parses .eh_frame metadata, caches CIE/FDE records, executes DWARF CFA programs, and registers itself as an architecture unwinder used for stack traces and return-address queries.

## Important APIs/Data Structures
- Key functions: `dwarf_frame_free_regs()`, `list_for_each_entry_safe()`, `list_for_each_entry()`, `dwarf_read_addr()`, `dwarf_read_uleb128()`, `dwarf_read_leb128()`, `dwarf_read_encoded_value()`, `dwarf_entry_len()`

## Control Flow
Initialization allocates mempools/caches, parses unwind sections from the core kernel and modules, registers the unwinder, and sets dwarf_unwinder_ready via early_initcall. At runtime dwarf_unwind_stack() locates the FDE for the current PC, applies CIE/FDE instructions to a dwarf_frame, handles special cases like ftrace and interrupt returns, and returns the previous frame. Cleanup/finalize paths manage module-provided unwind data.

## Dependencies
- Included headers indicate dependencies on `linux/kernel.h`, `linux/io.h`, `linux/list.h`, `linux/mempool.h`, `linux/mm.h`, `linux/elf.h`, `linux/ftrace.h`, `linux/module.h`, `linux/slab.h`, `asm/dwarf.h`.
- Lifecycle hooks are wired through initcalls: `dwarf_unwinder_init`.

## Integration Points
Feeds dumpstack.c, stacktrace.c, perf_callchain.c, and return_address.c through asm/unwinder.h. It also integrates with module loading via module_dwarf_finalize()/module_dwarf_cleanup() and with function-graph tracing via ftrace_graph_get_ret_stack().

## Risks
This is a large parser/interpreter for semi-structured unwind data and it runs in fragile debugging contexts. The file itself documents unsupported DWARF64 and incomplete DWARF_VAL_OFFSET handling. Any bug can produce wrong traces, lockups in oops paths, or failures to unwind across interrupts and traced frames.

## Test/Build Signals
- Build signals include early_initcall(dwarf_unwinder_init) and successful linkage of the module finalize/cleanup hooks. Runtime signals are accurate stack traces across normal calls, interrupts, and traced functions, plus correct unwinder registration messages reporting parsed CIE/FDE counts.
- Observed initcall hooks in the source: `dwarf_unwinder_init`.
