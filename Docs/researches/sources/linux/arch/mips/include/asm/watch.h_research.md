# Research: sources/linux/arch/mips/include/asm/watch.h

## Purpose
Declares the MIPS watch-register save/restore and probe helpers plus the lightweight restore macro glue. It is the public interface for hardware watchpoint state management.

## Important APIs/Data Structures
Callable surface: `mips_install_watch_registers`, `mips_read_watch_registers`, `mips_clear_watch_registers`, `mips_probe_watch_registers`. Key structs: `struct task_struct`, `struct cpuinfo_mips`. Prominent macros/constants: `__restore_watch`.

## Control Flow
Runtime behavior lives in the helper functions; the header’s macro layer conditionally restores watch registers based on CPU capability/config.

## Dependencies
Direct dependencies: `linux/bitops.h`, `asm/mipsregs.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by context switch code, ptrace/debug facilities, and CPU setup paths that discover watch-register availability.

## Risks
Watchpoint state is per-task architectural state. If save/restore integration is wrong, tasks can trigger each other’s debug traps.

## Test/Build Signals
Build behavior depends on `CONFIG_HARDWARE_WATCHPOINTS`. Extern or inline entry points exposed here include `mips_install_watch_registers`, `mips_read_watch_registers`, `mips_clear_watch_registers`, `mips_probe_watch_registers`.
