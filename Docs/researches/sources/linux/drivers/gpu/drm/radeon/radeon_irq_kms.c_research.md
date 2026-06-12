# Research: sources/linux/drivers/gpu/drm/radeon/radeon_irq_kms.c

## Purpose
This file wires Radeon KMS interrupt handling into the DRM core. It installs the IRQ handler, initializes vblank and MSI state, manages delayed hotplug/display work, and provides reference-counted helpers for enabling software, pageflip, audio format, HPD, and vblank-related interrupt sources.

## Important APIs/data structures
- `radeon_irq_kms_init()` and `radeon_irq_kms_fini()` initialize and tear down IRQ state.
- `radeon_driver_irq_handler_kms()` calls the ASIC interrupt processor and marks runtime PM activity.
- `radeon_irq_install()` and `radeon_irq_uninstall()` wrap `request_irq()`/`free_irq()`.
- `radeon_irq_kms_sw_irq_get()`, `radeon_irq_kms_sw_irq_put()`, and delayed variants manage ring software IRQ users.
- `radeon_irq_kms_pflip_irq_get()` and `radeon_irq_kms_pflip_irq_put()` manage pageflip/vblank IRQ demand per CRTC.
- `radeon_irq_kms_enable_afmt()`, `radeon_irq_kms_disable_afmt()`, `radeon_irq_kms_enable_hpd()`, and `radeon_irq_kms_disable_hpd()` update other interrupt bits.
- `radeon_irq_kms_set_irq_n_enabled()` is a register helper for per-source enable bits.

## Control flow
Initialization creates the IRQ spinlock, enables immediate vblank disable, initializes DRM vblank accounting, optionally enables MSI after ASIC/platform checks, creates work items, marks IRQs installed, and requests the PCI IRQ. Preinstall and uninstall paths clear all interrupt source state under `rdev->irq.lock` and call `radeon_irq_set()` to program hardware. The top-half calls `radeon_irq_process()`, while hotplug and DP work run later under mode-config locking and notify DRM/userspace.

## Dependencies
The file depends on Linux PCI/MSI, runtime PM, workqueues, DRM vblank/probe helpers, Radeon ASIC IRQ callbacks, Radeon audio work, and display connector hotplug functions. It uses constants from `radeon_mode.h` for HPD, CRTC, and AFMT array sizing.

## Integration points
Fence signaling depends on ring software IRQs. Page flips and vblank accounting depend on CRTC vblank interrupt flags. Connector probing and userspace hotplug uevents depend on delayed hotplug work. Audio HDMI update work is initialized here. The KMS vblank APIs in `radeon_kms.c` update the same `rdev->irq` state.

## Risks
Reference counters must not underflow; get/put imbalance can leave interrupts permanently enabled or disabled. MSI selection has hardware quirks, AGP exclusions, and IGP exceptions. Hotplug work can race mode-config initialization and therefore checks `mode_config_initialized`. All hardware IRQ state changes rely on holding `rdev->irq.lock`.

## Test/build signals
Boot logs should show "radeon: irq initialized" and optionally "radeon: using MSI." Runtime signals include working fences, vblank/pageflip completion, DP/HPD hotplug behavior, and lack of IRQ storm or missing interrupt messages. Build requires DRM vblank, PCI, and PM runtime interfaces.
