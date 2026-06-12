# Research: sources/linux/drivers/gpu/drm/gma500/power.h

## Purpose
Declares the common power-management API used by GMA500 display, driver, and chip-specific code.

## Important APIs/Data Structures
The header declares initialization and teardown (`gma_power_init()`, `gma_power_uninit()`), bus PM callbacks (`gma_power_suspend()`, `gma_power_resume()`), and register-access guards (`gma_power_begin()`, `gma_power_end()`).

## Control Flow
No executable control flow exists here. The API defines a usage pattern: initialize during driver load, wrap hardware register access with begin/end, and let bus PM call suspend/resume.

## Dependencies
Includes `<linux/pci.h>` and forward-declares `struct device` and `struct drm_device`.

## Integration Points
Included by display CRTC/LVDS code, chip device files, and `psb_drv.h`. The PM callbacks are wired into the PCI driver in `psb_drv.c`.

## Risks
The API relies on callers checking the boolean result of `gma_power_begin()` before touching hardware. The `force` parameter name in the header corresponds to `force_on` in implementation, which is minor but can obscure semantics.

## Test/Build Signals
Compile success validates prototypes against implementation. Runtime validation is indirect through display register accesses and suspend/resume behavior.
