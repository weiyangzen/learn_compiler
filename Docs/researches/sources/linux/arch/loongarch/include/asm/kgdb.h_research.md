# Research: sources/linux/arch/loongarch/include/asm/kgdb.h

## Purpose
Defines the LoongArch-side contract for KGDB register and breakpoint definitions. The file comment highlights copyright (c) 2023 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: GDB_SIZEOF_REG, DBG_PT_REGS_BASE, DBG_PT_REGS_NUM, DBG_PT_REGS_END, DBG_FPR_BASE, DBG_FPR_NUM, DBG_FPR_END, DBG_FCC_BASE, DBG_FCC_NUM, DBG_FCC_END
- enums: dbg_loongarch_regnum
- functions/hooks: kgdb_breakpoint_handler, kgdb_breakinst, arch_kgdb_breakpoint

## Control Flow
Control flow is mostly inline or deferred through helper declarations such as kgdb_breakpoint_handler, kgdb_breakinst, arch_kgdb_breakpoint. The header defines the sequencing rules and leaves the heavyweight implementation to architecture C or assembly code.

## Dependencies
- configuration toggles referenced directly: CONFIG_KGDB

## Integration Points
Integrated by kernel observability and debug features. Tracing, probes, breakpoints, and BUG/WARN handling all patch or interpret LoongArch instructions through this header.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
Signals come from architecture build coverage and from runtime fault, tracing, or interrupt paths reaching the expected handlers without corrupting the saved register frame.
