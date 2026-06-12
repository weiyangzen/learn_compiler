# Research: sources/linux/drivers/gpu/drm/i915/display/i9xx_display_sr.c

## Purpose
This file saves and restores legacy i9xx display state across suspend/resume or display reset paths. It preserves display arbitration, G4x GMBUS clock gating config, and scratch/SWF registers that older platforms use for firmware or display state.

## Important APIs and Data Structures
- `i9xx_display_sr_save(struct intel_display *display)` is the public save entry point.
- `i9xx_display_sr_restore(struct intel_display *display)` is the public restore entry point.
- `i9xx_display_save_swf()` and `i9xx_display_restore_swf()` implement platform-specific SWF register loops.
- Saved values live in `display->restore`, including `saveSWF0`, `saveSWF1`, `saveSWF3`, `saveDSPARB`, and `saveGCDGMBUS`.

## Control Flow
- Both public functions return immediately when `HAS_DISPLAY(display)` is false.
- Save reads `DSPARB` on display versions up to 4, reads PCI config word `GCDGMBUS` on display version 4, then saves SWF registers.
- Restore writes SWF registers first, restores `GCDGMBUS` on display version 4, then writes `DSPARB` on display versions up to 4.
- SWF save/restore differs between display version 2 mobile, display version 2 desktop, and later GMCH platforms.

## Dependencies
- Uses DRM device access for `display->drm->dev` and converts it to `struct pci_dev`.
- Uses `intel_de_read()` and `intel_de_write()` for MMIO registers.
- Uses `intel_pci_config.h` for `GCDGMBUS`, `intel_gmbus.h`, display register definitions, and `i9xx_wm_regs.h` for arbitration/SWF registers.

## Integration Points
- Suspend/resume or display state preservation code calls the public functions declared in `i9xx_display_sr.h`.
- Saved state is stored in the shared `intel_display` restore structure used by other display restore paths.
- PCI config restore participates in G4x GMBUS behavior after resume.

## Risks
- Platform conditionals are narrow; saving the wrong SWF bank count for a platform would restore invalid or incomplete state.
- Restore order matters because SWF and arbitration registers affect old display hardware behavior after resume.
- The code assumes `display->restore` fields are valid only after a matching save.
- PCI config access is only used for display version 4; future reuse must validate platform applicability.

## Test and Build Signals
- Build validation comes from compiling the i915 display restore path.
- Runtime validation requires suspend/resume on gen2 through gen4/GMCH hardware.
- Useful checks include SWF contents before/after resume, stable GMBUS operation on display version 4, and no display arbitration regressions.
- There is no direct debug logging in this file.
