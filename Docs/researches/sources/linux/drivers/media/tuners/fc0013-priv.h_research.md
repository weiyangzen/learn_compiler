# Research: sources/linux/drivers/media/tuners/fc0013-priv.h

## Purpose
Defines private FC0013 tuner state and logging macros used by the implementation.

## Important APIs/Data Structures
Macros `err`, `info`, and `warn` wrap `printk` with the `fc0013` prefix. `struct fc0013_priv` stores I2C adapter, address, dual-master flag, crystal-frequency selector, and cached `frequency`/`bandwidth`.

## Control Flow
No code runs in this header. `fc0013_attach` allocates and fills the structure; tuning updates cached state; release frees it through `fe->tuner_priv`.

## Dependencies
Depends on kernel logging and I2C/DVB types included by `fc0013.c`. The crystal selector aligns with `enum fc001x_xtal_freq` from the public header.

## Integration Points
Included by `fc0013.c` only. The state fields are consumed by register access, VHF tracking, PLL calculation, and getter callbacks.

## Risks
The logging macro names are generic and intentionally `#undef` existing names, so including this header broadly would be risky. Frequency thresholds depend on correct `xtal_freq` and `dual_master` values.

## Test/Build Signals
Build validates struct users in `fc0013.c`. Runtime signals include correctly prefixed logs and getter values matching the most recent successful tune.
