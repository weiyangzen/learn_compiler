# Research: sources/linux/arch/arm/mach-omap2/prminst44xx.h

## Purpose
This header publishes the OMAP4-style partition-aware PRM instance API used by the shared PRM backend and related PM code.

## Important APIs/data structures
- `PRM_INSTANCE_UNKNOWN` is the sentinel for an unset device instance.
- Accessor prototypes: `omap4_prminst_read_inst_reg()`, `omap4_prminst_write_inst_reg()`, and `omap4_prminst_rmw_inst_reg_bits()`.
- Reset/control prototypes: `omap4_prminst_global_warm_sw_reset()`, `omap4_prminst_is_hardreset_asserted()`, `omap4_prminst_assert_hardreset()`, and `omap4_prminst_deassert_hardreset()`.
- Initialization helpers: `omap4_prminst_set_prm_dev_inst()` and `omap_prm_base_init()`.

## Control flow
Declarative only. `prm44xx.c` calls the init helpers during backend setup and routes hard-reset/global-reset operations through the exported functions.

## Dependencies
- Implemented by `prminst44xx.c`.
- Consumed by `prm44xx.c` and any code that needs partitioned PRM register access.

## Integration points
- The OMAP4-style PRM backend uses this API for reset and register access.
- Voltage-path helpers in `prm44xx.c` rely indirectly on the device-instance state managed through this interface.

## Risks
- The API assumes the partition table and device instance are initialized out of band.
- There is a naming typo-like split between `omap4_prmst_get_prm_dev_inst()` and `omap4_prminst_set_prm_dev_inst()` that can confuse readers.

## Test/build signals
- Build signal is successful symbol resolution for the partitioned PRM helpers.
- Runtime signal through correct reset/global-reset behavior on OMAP4-style platforms.
