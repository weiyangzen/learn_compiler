# Research: sources/linux/arch/arm/mach-omap2/omap3-restart.c

## Purpose
Implements the common OMAP3 restart sequence, including propagation of a one-byte boot-mode hint before asserting a PRM system reset.

## Important APIs/Data Structures
- `void omap3xxx_restart(enum reboot_mode mode, const char *cmd)`

## Control Flow
When restart is requested, `omap3xxx_restart()` writes the first byte of `cmd` if present, otherwise `0`, into the control-module boot-mode register via `omap3_ctrl_write_boot_mode()`. It then calls `omap_prm_reset_system()` to reset the SoC.

## Dependencies
- Control-module helper `omap3_ctrl_write_boot_mode()`.
- PRM reset helper `omap_prm_reset_system()`.

## Integration Points
- Used by OMAP3-family machine/reboot plumbing.
- Differs from OMAP2/4 restart handlers by explicitly persisting a small boot-mode value.

## Risks
- Only the first byte of `cmd` is preserved, so richer reboot commands are truncated by design.
- There is no confirmation that the boot-mode write succeeded before reset.

## Test/Build Signals
- Small runtime-only helper with no explicit init registration inside this file.
- Practical validation is reboot reason/boot-mode behavior on OMAP3 hardware.
