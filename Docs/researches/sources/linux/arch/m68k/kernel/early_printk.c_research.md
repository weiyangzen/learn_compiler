# Research: sources/linux/arch/m68k/kernel/early_printk.c

## Purpose
Installs a temporary boot console for m68k early printk, selecting board-specific write callbacks for MVME147 and MVME16x and falling back to the low-level `debug_cons_nputs` routine.

## Important APIs/Data Structures
- Call surface: `debug_cons_nputs`, `register_console`, `early_param`, `unregister_console`, `late_initcall`

## Control Flow
`setup_early_printk()` is registered with `early_param("earlyprintk", ...)`; it refuses re-entry, chooses the write hook from machine-detection macros, registers the boot console, and leaves it active until `late_initcall(unregister_early_console)` removes the fallback implementation that resides in discarded init text.

## Dependencies
- Direct includes: `linux/kernel.h`, `linux/console.h`, `linux/init.h`, `linux/string.h`, `asm/setup.h`, `../mvme147/mvme147.h`, `../mvme16x/mvme16x.h`
- Cross-links to other listed m68k files: `sources/linux/arch/m68k/include/asm/string.h`, `sources/linux/arch/m68k/include/asm/setup.h`, `sources/linux/arch/m68k/include/uapi/asm/setup.h`

## Integration Points
It integrates with core kernel subsystems through the arch hooks or proc/init/build interfaces declared in this file. Within the listed subset, the most immediate neighbors are `string.h`, `setup.h`, `setup.h`.

## Risks
The fallback writer is only safe before init sections are freed, which is why the late init cleanup matters. Platform detection mistakes route early logs to the wrong UART path or to the generic debug routine.

## Test/Build Signals
Useful signals are boot-time console output on targeted boards and absence of post-init calls into discarded `debug_cons_nputs` code. Build coverage is shallow because most behavior depends on machine-specific bring-up.
