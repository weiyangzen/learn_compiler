# Research: sources/linux/arch/powerpc/xmon/xmon.c

## Purpose
This is the implementation of xmon, the in-kernel interactive PowerPC monitor/debugger. It owns command parsing, register and memory inspection, breakpoint management, stack tracing, fault recovery, CPU coordination, and debugger hook registration.

## Important APIs/data structures
The core runtime state includes global flags such as `xmon_on`, `xmon_is_ro`, `in_xmon`, and fault-jump buffers. Breakpoints are tracked in `struct bpt` arrays: `bpts[]` for software/instruction breakpoints, `dabr[]` for hardware data breakpoints, and `iabr` for the current hardware instruction breakpoint. Key exported or externally visible entry points are `xmon()`, `xmon_irq()`, `xmon_setup()`, and `print_address()`.

## Control flow
`xmon()` snapshots registers if needed and enters `xmon_core()`. `xmon_core()` serializes entry, prints context, removes or installs breakpoints as needed, and runs `cmds()` until the session exits. `cmds()` dispatches subcommands for memory, registers, symbols, tracing, breakpoints, cache operations, CPU switching, and firmware logs. Fault-prone operations route through `mread()`, `mwrite()`, `mread_instr()`, `read_spr()`, and `write_spr()`, all guarded by `setjmp`/`longjmp` via `xmon_fault_handler()` and `handle_fault()`. Hook functions such as `xmon_bpt()`, `xmon_sstep()`, `xmon_break_match()`, and `xmon_iabr_match()` re-enter the monitor on matching debug events.

## Dependencies
The file depends heavily on PowerPC kernel internals: trap/register formats, instruction helpers, text patching, hardware breakpoints, kallsyms, SMP/IPI control, firmware interfaces like OPAL, and debugfs/sysrq plumbing. It also depends on `xmon_bpts.h` and the SPR access helpers.

## Integration points
It integrates with the architecture debugger hook table (`__debugger*` function pointers), sysrq, debugfs, early boot parameters (`early_param("xmon", ...)`), kallsyms, printk dump iterators, and hardware breakpoint backends. On the user side, it is the command shell for nearly all xmon functionality.

## Risks
This file mutates live kernel state, patches instructions, reads arbitrary memory, and may execute function pointers from monitor input. Read-only mode reduces that risk but does not eliminate exposure from inspection paths. SMP coordination, prefixed-instruction handling, and fault recovery are especially sensitive; regressions there can hang the machine or corrupt execution flow.

## Test/build signals
Build signals include successful compilation against many arch-specific headers and correct linkage of debugger hooks. Runtime signals are stronger: sysrq-x entry, breakpoint insertion/removal, safe handling of bad memory/SPR accesses, disassembly output, CPU switching in SMP builds, and clean behavior when xmon is disabled, read-only, or locked down.
