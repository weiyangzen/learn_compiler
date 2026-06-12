# Research: sources/linux/drivers/gpu/drm/hisilicon/hibmc/hibmc_drm_drv.c

## Purpose
- Implements the main PCI DRM driver for HiSilicon hibmc display hardware.
- Owns DRM device allocation/registration, MMIO and VRAM setup, KMS initialization, interrupt setup, power/gate control, suspend/resume, and module registration.

## Important APIs/Data Structures
- `hibmc_driver` defines DRM driver features, GEM file ops, fbdev TTM helpers, VRAM debugfs, and dumb-buffer creation.
- Interrupt handlers `hibmc_interrupt()` and `hibmc_dp_interrupt()` process vblank and DP HPD interrupt sources.
- `hibmc_kms_init()` configures mode limits, initializes the display engine, optional DP, VDAC, and encoder clone masks.
- Power helpers `hibmc_set_power_mode()` and `hibmc_set_current_gate()` are used by display-engine code.
- PCI lifecycle functions are `hibmc_pci_probe()`, `hibmc_pci_remove()`, and `hibmc_pci_shutdown()`.

## Control Flow
- Probe removes conflicting framebuffer apertures, allocates the managed DRM device, enables PCI, sets bus master, loads hardware/KMS/interrupt resources, registers DRM, and starts default clients.
- Hardware load maps BAR1 MMIO, configures power/gates/local memory reset, initializes the VRAM manager from BAR0, builds KMS objects, initializes vblank, installs MSI handlers, and resets mode state.
- KMS init always initializes the CRTC/plane and VDAC path; DP initialization is conditional on a readable nonzero SerDes control register.
- MSI setup requests one vblank IRQ and, if available, a second threaded DP HPD IRQ.
- Suspend/resume delegates to DRM mode-config helpers.

## Dependencies
- Depends on PCI, aperture conflict removal, DRM managed allocation, DRM atomic helpers, GEM VRAM/TTM/fbdev helpers, vblank, and module PCI registration.
- Includes DP register definitions to probe DP availability and service DP interrupt status.

## Integration Points
- Ties together `hibmc_drm_de.c`, `hibmc_drm_dp.c`, `hibmc_drm_vdac.c`, and `hibmc_drm_i2c.c`.
- Supplies exported power/gate helpers used by CRTC atomic paths.
- Registers against Huawei PCI device ID `0x1711`.

## Risks
- Optional second MSI vector controls DP HPD; systems that allocate only one vector will not request the DP threaded interrupt.
- DP presence detection uses a register read heuristic, so bad MMIO values can skip or attempt DP initialization incorrectly.
- Error cleanup relies on `hibmc_unload()` and managed resources; ordering around registered DRM clients and IRQs must remain correct.
- `mode_config.max_height` is set explicitly here and constrains all connectors, including EDID fallback modes.

## Test/Build Signals
- Build with `CONFIG_DRM_HISI_HIBMC` verifies DRM, PCI, VRAM, and DP symbol integration.
- Runtime signals include successful PCI bind, BAR mapping, VRAM manager initialization, vblank IRQ delivery, DP HPD IRQ wakeups, and clean suspend/resume/shutdown.
