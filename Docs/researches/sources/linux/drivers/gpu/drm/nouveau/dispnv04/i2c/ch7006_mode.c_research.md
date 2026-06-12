# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv04/i2c/ch7006_mode.c

## Purpose
This file contains the CH7006 TV encoder timing database and the code that converts DRM mode and connector properties into CH7006 register state. It covers TV norm selection, supported scaled modes, subcarrier and PLL calculations, power-state programming, property-derived picture controls, and raw I2C register save/load helpers.

## Important APIs/Data Structures
- `ch7006_tv_norm_names[]`, `ch7006_tv_norms[]`, and `ch7006_modes[]` define user-visible TV norm names, norm timing/color parameters, and the driver mode table.
- `ch7006_lookup_mode()` validates a DRM mode against the current norm and supported CH7006 table entries.
- `ch7006_setup_levels()`, `ch7006_setup_subcarrier()`, `ch7006_setup_pll()`, `ch7006_setup_power_state()`, and `ch7006_setup_properties()` populate `struct ch7006_state` registers from `struct ch7006_priv`.
- `ch7006_write()`, `ch7006_read()`, `ch7006_state_load()`, and `ch7006_state_save()` are the low-level I2C register access and state transfer routines.

## Control Flow
Mode setup starts by matching the requested DRM mode with `ch7006_lookup_mode()`. Once `priv->mode` and `priv->norm` are established by the encoder driver, the setup helpers fill the saved register image: DAC black level and brightness, subcarrier increment, closest PLL divider pair, output power routing, flicker/contrast/position, and scaling-derived margins. `ch7006_state_load()` then writes the prepared register image in a fixed order, while `ch7006_state_save()` reads the same register set and normalizes the flicker-filter bit ordering.

## Dependencies
The file depends on `ch7006_priv.h` for fixed-point helpers, bitfield macros, register numbers, private state, and the `nouveau_i2c_encoder_get_client()` accessor. It uses Linux I2C transfer primitives and DRM display mode structures indirectly through that header.

## Integration Points
The functions are consumed by the CH7006 I2C encoder driver to implement mode validation, mode programming, DPMS, property changes, and suspend/resume state preservation. The state ultimately feeds NV04 TV encoder creation through the generic nouveau I2C encoder wrapper and the external CH7006 chip bound in `tvnv04.c`.

## Risks
The PLL search is exhaustive over hard-coded CH7006 limits and assumes integer kHz arithmetic is close enough for all mode table clocks. Several TV norms are documented in comments as working but undocumented, so regressions can be hardware-specific. Register writes are unchecked beyond logging I2C errors, and a failed read returns zero, which can silently poison saved state.

## Test/Build Signals
Build coverage requires the CH7006 driver objects to compile with the bitfield macros and fixed-point constants. Runtime signals are successful TV norm mode probing, correct DPMS behavior across S-Video/composite/SCART, stable picture position/brightness/contrast changes, and absence of I2C error logs during save, load, and mode set.
