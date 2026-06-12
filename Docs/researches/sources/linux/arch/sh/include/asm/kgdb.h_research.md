# Research: sources/linux/arch/sh/include/asm/kgdb.h

## Purpose
Defines the SH kgdb register model, trap encoding, and helper functions used by the remote debugger stub.

## Important APIs/Data Structures
- Primary callable routines include `arch_kgdb_breakpoint`.
- Key data structures or typed layouts include `enum regnames`.
- Important macros and constants include `__ASM_SH_KGDB_H`, `_GP_REGS`, `_EXTRA_REGS`, `GDB_SIZEOF_REG`, `DBG_MAX_REG_NUM`, `NUMREGBYTES`, `BREAK_INSTR_SIZE`, `BUFMAX`, ....
- Direct include dependencies visible in the file are `<asm/cacheflush.h>`, `<asm/ptrace.h>`.

## Control Flow
- The file's executable flow is concentrated in `arch_kgdb_breakpoint`, which are the main entry points other SH code reaches.
- Inline or out-of-line assembly sequences are part of the control path, so register conventions and exception-table annotations matter as much as C structure.

## Dependencies
- Direct include dependencies are `<asm/cacheflush.h>`, `<asm/ptrace.h>`.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_SMP`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- Because this file lives in architecture-local low-level code, many regressions only appear on SH hardware or emulation rather than in host-side tests.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `arch_kgdb_breakpoint`.
- File shape signal: this header is 38 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
