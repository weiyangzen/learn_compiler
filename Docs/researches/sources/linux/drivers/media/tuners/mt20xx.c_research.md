# Research: sources/linux/drivers/media/tuners/mt20xx.c

## Purpose
`mt20xx.c` implements legacy Microtune MT2032 and MT2050 tuner support. It is split from the older generic tuner module and provides analog TV, digital TV, and radio tuning through `dvb_tuner_ops` backed by `tuner-i2c` helper transfers.

## Important APIs and Data Structures
- `struct microtune_priv` stores `tuner_i2c_props`, oscillator gain `xogc`, and cached tuned frequency.
- `microtune_part[]` maps detected part IDs to readable names.
- `mt2032_compute_freq()` calculates MT2032 LO1/LO2 divider fields, VCO select, LO2 fractional numerator, and register buffer values.
- `mt2032_set_if_freq()`, `mt2032_check_lo_lock()`, and `mt2032_optimize_vco()` implement MT2032 programming, lock polling, and optional VCO selection refinement.
- `mt2050_set_if_freq()` calculates and writes MT2050 LO registers; `mt2050_set_antenna()` switches the configured antenna path.
- `mt2032_tuner_ops` and `mt2050_tuner_ops` expose `set_analog_params`, `release`, and `get_frequency`.
- `microtune_attach()` is the exported attachment entry point and performs part detection.

## Control Flow
Attach allocates `microtune_priv`, stores it in `fe->tuner_priv`, reads a 21-byte register block from the tuner, logs company/part/revision fields, dispatches by part ID, and calls either `mt2032_init()` or `mt2050_init()`. Each init routine programs startup registers, installs the correct tuner ops, and leaves the frontend ready for analog parameter calls. Unsupported parts log a message and return `NULL`.

For MT2032 tuning, `mt2032_set_params()` selects radio or TV frequency conversion, calls the corresponding helper, and updates cached frequency. TV uses NTSC/PAL IF choices; radio uses different IF2 values and a 1085 MHz first IF center. The lower-level path computes PLL fields, sends selected register ranges, polls lock twice, optionally adjusts VCO, reinitializes PLLs with LINT if needed, and writes LOGC. MT2050 tuning follows a similar mode split, computes LO fields from a 1218 MHz first IF, sends six registers, and switches TV/radio antenna module parameters.

## Dependencies
The file depends on Linux I2C, delay, slab, videodev2, DVB frontend types, and the local `tuner-i2c.h` plus `mt20xx.h`. Module parameters `debug`, `optimize_vco`, `tv_antenna`, and `radio_antenna` affect runtime behavior.

## Integration Points
Analog bridge drivers call `microtune_attach(fe, i2c_adap, i2c_addr)`. The tuner ops consume `struct analog_parameters`, including `mode`, `std`, and `frequency`. The driver uses `tuner_i2c_xfer_send()` and `tuner_i2c_xfer_recv()` rather than raw I2C messages.

## Risks
Unsupported detected parts leak the allocated `microtune_priv` because `microtune_attach()` returns `NULL` without freeing after setting `fe->tuner_priv`. MT2032 spur checking currently only logs detections and does not adjust the frequency. Several I2C transfer return values are ignored or only warned on, so tuning may continue after partial failures. Frequency arithmetic is integer-heavy and mixes V4L2 units with Hz, so mode-specific conversions are easy to break. `optimize_vco`, TV antenna, and radio antenna are global module parameters and can affect all attached devices.

## Test and Build Signals
Build signals include the exported `microtune_attach()` symbol and Kconfig gating in `mt20xx.h`. Runtime signals include company/part/revision logs, hexdumps with debug, PLL lock warnings, VCO debug, and selected tuner name in `fe->ops.tuner_ops.info.name`. Tests should cover MT2032 and MT2050 identification, unsupported part cleanup expectations, analog TV standards, radio tuning, digital-TV IF2 selection for MT2050, antenna module parameters, and PLL lock timeout behavior.
