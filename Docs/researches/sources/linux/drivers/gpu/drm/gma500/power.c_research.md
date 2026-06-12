# Research: sources/linux/drivers/gpu/drm/gma500/power.c

## Purpose
Implements common GMA500 runtime and system power-management glue. It wraps display-island power usage, system suspend/resume, PCI state save/restore, and chip-specific display power hooks.

## Important APIs/Data Structures
Public APIs are `gma_power_init()`, `gma_power_uninit()`, `gma_power_suspend()`, `gma_power_resume()`, `gma_power_begin()`, and `gma_power_end()`. It operates on `drm_psb_private`, especially `ops`, saved PCI register fields, and `pm_initialized`.

## Control Flow
Init derives APM/OSPM bases, runs optional chip PM init, and takes a runtime PM reference because runtime suspend is documented as currently broken. System suspend uninstalls IRQs, saves display registers through chip ops, powers down display, saves PCI config, disables the PCI device, and enters D3hot. Resume restores PCI D0/config, re-enables the device, powers up display, restores GTT/GEM and display registers, then reinstalls IRQs. `gma_power_begin()` either forces resume or takes a reference only if already active.

## Dependencies
Depends on PCI PM, runtime PM, GTT/GEM resume helpers, IRQ helpers, and chip-specific `psb_ops` callbacks.

## Integration Points
Used throughout display code before register access. Hooked into `psb_pm_ops` in `psb_drv.c`.

## Risks
Runtime PM is intentionally held active, so power savings are limited. `gma_power_resume()` ignores the return value from `gma_resume_pci()`. Callers must pair every successful `gma_power_begin()` with `gma_power_end()`.

## Test/Build Signals
Signals include successful system suspend/resume, no unbalanced runtime PM warnings, restored display output, and IRQs functioning after resume.
