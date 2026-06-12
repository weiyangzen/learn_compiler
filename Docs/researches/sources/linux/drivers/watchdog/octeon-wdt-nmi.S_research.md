# Research: sources/linux/drivers/watchdog/octeon-wdt-nmi.S

## Purpose
This assembly file implements the second-stage OCTEON watchdog NMI handler. It preserves CPU register state in CVMSEG, creates a temporary stack, and calls the C third-stage handler `octeon_wdt_nmi_stage3()` for diagnostic output before reset.

## Important APIs/data structures
The exported symbol is `octeon_wdt_nmi_stage2`. `SAVE_REG(r)` stores MIPS general registers into the top of CVMSEG. Constants `CVMSEG_BASE` and `CVMSEG_SIZE` define the emergency save area. The code uses MIPS CP0 registers, especially CVMMEMCTL and debug scratch register `$31`.

## Control flow
On NMI entry, the handler clears data cache state needed for CVMSEG, expands CVMSEG through CVMMEMCTL, restores `k0` from debug scratch, saves all 32 general-purpose registers, clears remaining CVMSEG space for a hardware erratum, sets `sp` below the saved register frame, loads `octeon_wdt_nmi_stage3`, and calls it with the saved-register pointer in `a0`. If the C handler returns, the assembly loops forever while hardware reset proceeds.

## Dependencies
It depends on OCTEON/MIPS assembly conventions, `<asm/asm.h>`, `<asm/regdef.h>`, CVMSEG availability, and the C symbol `octeon_wdt_nmi_stage3()` in `octeon-wdt-main.c`.

## Integration points
`octeon-wdt-main.c` installs this function pointer into each core's boot vector when a CPU comes online. The C stage expects the register array layout created here and prints it to the boot console.

## Risks
NMI context cannot rely on normal kernel stack, locks, or memory mappings, so register preservation and CVMSEG setup must remain exact. Any ABI mismatch between the saved layout and `octeon_wdt_nmi_stage3()` would corrupt diagnostics. The final infinite loop is intentional because returning from this emergency path is unsupported.

## Test/build signals
Build signals include successful MIPS assembly and symbol resolution to the C stage. Runtime validation is mainly fault-injection: a watchdog NMI should produce a complete register dump from `octeon_wdt_nmi_stage3()` and then reset rather than returning to normal execution.
