# Research: sources/linux/include/linux/kdb.h

## Purpose
`kdb.h` defines architecture-independent Kernel Debugger shell types, flags, registration APIs, command permissions, and KGDB/KDB integration hooks.

## Important APIs and Data Structures
Important types include `kdb_cmdflags_t`, `kdb_func_t`, `kdbtab_t`, `kdb_reason_t`, and `enum kdb_msgsrc`. With `CONFIG_KGDB_KDB`, it declares global debugger state, return codes, `kdb_printf()`, `vkdb_printf()`, `kdb_init()`, polling hooks, `kdb_process_cpu()`, signal sending, kallsyms walking, command registration, and print-lock CPU checks.

## Control Flow
KDB commands are registered in a command table with permission and repeat flags. Debugger entry paths pass a reason enum and registers to KDB internals. Printing can be trapped from printk or direct KDB calls. Without `CONFIG_KGDB_KDB`, init, print, and registration APIs compile to harmless stubs.

## Dependencies
The header depends on list and SMP helpers, and conditionally on init, sched, and atomic headers. Kallsyms support changes symbol walking behavior.

## Integration Points
KGDB, console polling devices, keyboard input, panic/oops handling, kallsyms, and module listing use these interfaces. Command flags provide policy for memory/register access, flow control, signals, and reboot.

## Risks
Debugger command permissions are security-sensitive. KDB runs in exceptional contexts where migration, console availability, and IPI state matter. Stubbed builds may make registration appear successful while no debugger exists.

## Test/Build Signals
Build signals include `CONFIG_KGDB_KDB` and `CONFIG_KALLSYMS`. Runtime signals include entering KDB via breakpoint/oops/NMI/keyboard, command registration, permission enforcement, polling input, and safe printk integration.
