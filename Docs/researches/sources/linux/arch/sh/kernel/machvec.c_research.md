# Research: sources/linux/arch/sh/kernel/machvec.c

## Purpose
Selects and finalizes the active SH machine vector, which abstracts platform-specific low-level operations such as IO and interrupt demuxing.

## Important APIs/Data Structures
- Key functions: `get_mv_byname()`, `early_parse_mv()`, `sh_mv_setup()`

## Control Flow
get_mv_byname() scans the machine-vector section, early_parse_mv() captures an optional `sh_mv=` boot parameter, and sh_mv_setup() chooses the final vector, copies defaults, and finalizes low-level function pointers before the init section is discarded.

## Dependencies
- Included headers indicate dependencies on `linux/init.h`, `linux/string.h`, `asm/machvec.h`, `asm/sections.h`, `asm/addrspace.h`, `asm/setup.h`, `asm/io.h`, `asm/irq.h`, `asm/processor.h`.
- Boot-time parameter parsing is exposed through `sh_mv` -> `early_parse_mv`.

## Integration Points
This file is the bridge between generic SH core code and board-specific machvec definitions embedded elsewhere. setup.c exports the chosen sh_mv, and many low-level asm/io and IRQ paths consume its function pointers.

## Risks
If selection fails, the kernel panics deliberately. Partial or misaligned machine-vector initialization is equally dangerous because every low-level IO/IRQ operation depends on these callbacks.

## Test/Build Signals
- Build signals include the early_param hook and successful linkage of the machvec section scanning logic. Runtime signals are correct `sh_mv=` override handling and working low-level platform operations after setup.
