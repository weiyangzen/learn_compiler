# Research: sources/linux/drivers/soc/ti/pruss.h

## Purpose
Provides local PRUSS CFG register offsets, bit masks, and small regmap helper functions used by `pruss.c` to read and update PRU-ICSS subsystem configuration registers.

## Important APIs/Data Structures
Defines CFG offsets such as `PRUSS_CFG_GPCFG`, `PRUSS_CFG_MII_RT`, `PRUSS_CFG_IEPCLK`, and `PRUSS_CFG_SPP`, along with masks for PRU GPI mode, GPMUX selection, MII RT event enable, and XFR shift enable bits. Inline helpers are `pruss_cfg_read` and `pruss_cfg_update`.

## Control Flow
The header has no independent runtime flow. `pruss.c` initializes `pruss->cfg_regmap`, then exported PRUSS configuration APIs call these inline helpers to validate the PRUSS pointer and delegate to `regmap_read` or `regmap_update_bits`.

## Dependencies
Depends on `linux/bits.h`, `linux/regmap.h`, and the externally defined `struct pruss` containing `cfg_regmap`.

## Integration Points
This is the local bridge between PRUSS exported APIs and the CFG MMIO block. It is included only by `pruss.c` in this subset and keeps register definitions near the implementation rather than in the broader public PRUSS header.

## Risks
Incorrect masks or shifts directly affect PRU pin/mux, GPI, MII RT, and XFR behavior. The inline helpers only check for null/error `pruss`; they assume `cfg_regmap` has been initialized and that callers pass valid register offsets.

## Test/Build Signals
Build coverage comes from compiling `pruss.c`. Runtime validation is indirect: `pruss_cfg_get_gpmux`, `pruss_cfg_set_gpmux`, `pruss_cfg_gpimode`, `pruss_cfg_miirt_enable`, and `pruss_cfg_xfr_enable` should update only their intended CFG bits on supported PRUSS hardware.
