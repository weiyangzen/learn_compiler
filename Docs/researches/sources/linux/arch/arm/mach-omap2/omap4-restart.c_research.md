# Research: sources/linux/arch/arm/mach-omap2/omap4-restart.c

## Purpose
Provides the common OMAP4/OMAP5 software restart hook.

## Important APIs/Data Structures
- `void omap44xx_restart(enum reboot_mode mode, const char *cmd)`

## Control Flow
The handler currently ignores `mode` and `cmd`, aside from a comment noting future scratchpad use, and directly calls `omap_prm_reset_system()` to reset the SoC.

## Dependencies
- OMAP PRM reset support from `prm.h`.

## Integration Points
- Used by machine restart plumbing for OMAP4 and OMAP5 class systems.
- Simpler than the OMAP2 and OMAP3 variants because it performs no clock or boot-mode staging.

## Risks
- Any reboot mode or command persistence expected by higher layers is not implemented.
- With no pre-reset sequencing here, all assumptions are pushed into PRM hardware behavior and any surrounding boot firmware.

## Test/Build Signals
- Minimal source with no dedicated logs or init registration.
- Validation is straightforward: successful reset on matching hardware.
