# Research: sources/linux/drivers/gpu/drm/mgag200/mgag200_drv.h

## Purpose
`mgag200_drv.h` is the central internal API for the mgag200 driver. It defines register access macros, driver identity, DAC defaults, common state structures, per-variant capability tables, function-pointer contracts, device containers, and prototypes for core, variant, mode, output, and BMC helpers.

## Important APIs/Data Structures
- Register macros: `RREG8/WREG8/RREG32/WREG32`, VGA indexed register helpers, DAC access helpers, and `MGAG200_DAC_DEFAULT`.
- Core structures: `struct mgag200_pll_values`, `struct mgag200_crtc_state`, `struct mgag200_device_info`, `struct mgag200_device_funcs`, and `struct mga_device`.
- Variant containers: `struct mgag200_g200_device` and `struct mgag200_g200se_device`.
- `enum mga_type` identifies all PCI-dispatched variants.
- Helper macro bundles define shared DRM plane and CRTC function tables.

## Control Flow
The header has no direct flow, but it encodes driver layering. PCI/variant code allocates a `struct mga_device`, installs `mgag200_device_info` and `mgag200_device_funcs`, then mode code calls the registered PLL check/update callbacks during atomic modesets.

## Dependencies
It depends on Linux VGA types, DRM connector/CRTC/encoder/GEM/plane headers, and `mgag200_reg.h`. Most source files include this header for register I/O and shared declarations.

## Integration Points
All mgag200 C files integrate through this header. Variant files publish constructors to `mgag200_drv.c`; `mgag200_mode.c` publishes CRTC/plane helpers; VGA files publish output init functions; BMC files publish scanout coordination helpers.

## Risks
- Register macros assume a local variable named `mdev`; this is concise but fragile in refactors.
- `mgag200_device_info` drives mode limits, BMC sync, I2C pins, and start-address quirks, so bad table values affect multiple subsystems.
- PLL callbacks must store results in `mgag200_crtc_state.pixpllc` during atomic check before update is called.
- Shared macro bundles for DRM function tables can hide which callbacks a variant actually installs.

## Test/Build Signals
Build signals include all source files compiling with the shared macros and prototypes. Runtime signals include correct variant dispatch, PLL programming, DDC pins, BMC sync behavior, and CRTC/plane helper operation.
