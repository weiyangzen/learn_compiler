# Research: sources/linux/arch/sh/Kconfig.debug

## Purpose
Defines SH-specific debugging and diagnostics options such as BIOS-assisted early printk, stack
debugging, alternate stack sizing, code dumps, and the DWARF unwinder.

## Important APIs/Data Structures
Important options are `SH_STANDARD_BIOS`, `STACK_DEBUG`, `EARLY_PRINTK`, `4KSTACKS`, `IRQSTACKS`,
`DUMP_CODE`, `DWARF_UNWINDER`, `SH_NO_BSS_INIT`, and the derived `MCOUNT` symbol.

## Control Flow
The menu flow is entirely dependency-driven: most options are visible only under `DEBUG_KERNEL`,
some depend on specific platform assumptions such as `SH_STANDARD_BIOS`, and a few select helper
symbols like `FRAME_POINTER`. The file mostly documents tradeoffs around boot-time observability
versus size and performance.

## Dependencies
Depends on generic debug-related Kconfig symbols and on SH-specific boot environments. It also feeds
build logic elsewhere, such as `CONFIG_MCOUNT` in the architecture Makefile.

## Integration Points
Integration points include the early console path, unwinder selection, stack-management code, and
function tracing. The file lets SH-specific debugging affordances plug into the same generic debug
configuration flow as other architectures.

## Risks
Risks are the classic debug tradeoffs: heavy overhead for stack checks, larger kernels for DWARF
unwind tables or code dumps, and incorrect assumptions about firmware-provided BIOS services. The
`SH_NO_BSS_INIT` option is particularly dangerous because it assumes already-zeroed memory.

## Test/Build Signals
Build signals are visible in compiler flags and selected objects rather than runtime output from
this file itself. Validation is configuration and boot behavior, not unit tests.
