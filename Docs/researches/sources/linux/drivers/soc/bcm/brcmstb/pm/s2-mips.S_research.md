# Research: sources/linux/drivers/soc/bcm/brcmstb/pm/s2-mips.S

## Purpose
Provides the MIPS assembly routine for Broadcom STB S2 standby entry and resume. It performs cache-locking, PM register programming, interrupt wait, MEMC PLL recovery wait, and state restoration.

## Important APIs/Data Structures
Exports `brcm_pm_do_s2(u32 *params)`. The parameter array contains AON base, DDR PHY base, timer base, I-cache line size, restart vector address, and restart vector size. Constants come from `pm.h`.

## Control Flow
The routine saves callee registers, unpacks parameters, locks its own code and the restart vector into I-cache, writes `PM_S2_COMMAND` to AON PM control, enables CP0 interrupt 2, and executes `wait`. On wake it polls DDR PHY PLL status, uses TIMER1 for a recovery delay, clears PM control, unlocks I-cache lines, restores CP0 status and saved registers, then returns zero.

## Dependencies
Depends on BMIPS/MIPS CP0 status semantics, AON registers, DDR PHY status bit 0, timer register layout, and caller-provided cache-line/restart-vector metadata.

## Integration Points
Called only by `brcmstb_pm_s2()` in `pm-mips.c`. It relies on C code to prepare vector routing and hardware handshakes before entry.

## Risks
Assembly register save/restore, cache locking, and timer delay assumptions are fragile. Incorrect parameter order or cache-line size can leave code unavailable during standby or corrupt resume state.

## Test/Build Signals
Linked through the PM Makefile under `CONFIG_BMIPS_GENERIC`. Hardware S2 resume must return to the caller without losing interrupt vector state or DDR readiness.
