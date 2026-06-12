# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dce60/hw_factory_dce60.c

## Purpose
Defines the DCE 6.0 GPIO hardware factory for Southern Islands-era builds, wiring DDC and HPD hardware objects to DCE 6 register tables.

## Important APIs/Data Structures
Exports `dal_hw_factory_dce60_init(struct hw_factory *factory)`. It defines DCE6-specific HPD register/mask macro lists and DDC data/clock register arrays, then installs a `hw_factory_funcs` table.

## Control Flow
`define_ddc_registers` selects the data or clock DDC descriptor by `GPIO_ID_DDC_DATA` or `GPIO_ID_DDC_CLOCK`. `define_hpd_registers` assigns HPD descriptors. Init fills pin counts: 8 DDC data/clock entries, 7 generic, 6 HPD, 31 GPIO pad, 2 sync, and 4 GSL.

## Dependencies
Requires DCE 6 register/mask headers, the generic GPIO/DDC/HPD object headers, `reg_helper.h`, `hpd_regs.h`, and `ddc_regs.h`.

## Integration Points
Selected by `hw_factory.c` when `CONFIG_DRM_AMD_DC_SI` enables DCE 6 versions; consumed by `gpio_service.c` during GPIO open.

## Risks
The factory advertises generic/sync/GSL counts but only provides DDC and HPD register-definition callbacks.

## Test/Build Signals
Compile signal depends on SI configuration and DCE6 register symbols. Runtime signal is DDC/HPD pin open/configuration on DCE6 hardware.
