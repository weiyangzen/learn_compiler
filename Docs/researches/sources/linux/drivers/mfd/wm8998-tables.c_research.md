# Research: sources/linux/drivers/mfd/wm8998-tables.c

## Purpose
This file provides data tables and support objects for WM8998-class Arizona codecs. It defines a revision patch, always-on and main IRQ chips, register defaults, readable and volatile register predicates, and the I2C regmap configuration consumed by the Arizona MFD core.

## Important APIs/Data Structures
- `wm8998_rev_a_patch[]` is registered by `wm8998_patch()` for the device.
- `wm8998_aod_irqs[]` and `wm8998_aod` describe always-on events including mic-detect clamp, GPIO5 edge, and jack-detect edge interrupts.
- `wm8998_irqs[]` and `wm8998_irq` describe the main five-register interrupt block, including GPIO, thermal, headphone/mic detect, ASRC, AIF, clock, and boot events.
- `wm8998_reg_default[]` contains the regcache default set.
- `wm8998_readable_register()` enumerates supported WM8998 registers, including additional WM8998 features such as AIF3, SPDIF transmit, ASRC, DRE/EDRE, and broader output routing.
- `wm8998_volatile_register()` marks reset, write sequencer controls, live status, IRQ, AOD, FX, and ASRC status registers as volatile.
- Exported `wm8998_i2c_regmap` uses 32-bit big-endian register addresses, 16-bit big-endian values, max register `0x31ff`, Maple cache, defaults, and access predicates.

## Control Flow
This file contributes static data and callbacks, not a standalone bus driver. The Arizona parent calls `wm8998_patch()` during setup, which unconditionally registers the revision-A patch table with the device regmap. The parent also uses `wm8998_aod`, `wm8998_irq`, and `wm8998_i2c_regmap` when setting up IRQ handling and register access. Every later regmap access can consult the readable and volatile callbacks.

## Dependencies
- Linux module, device, and regmap infrastructure.
- Arizona core and register headers define `struct arizona`, IRQ constants, and register/mask names.
- Local `"arizona.h"` ties the table exports into the Arizona MFD driver family.

## Integration Points
- Selected by the Arizona MFD core for WM8998-class devices.
- The regmap config is shared by codec and accessory-detection subdrivers that access audio routes, clocks, ASRC, SPDIF, GPIO, IRQ, and status registers.
- The AOD IRQ chip includes wake configuration via `wake_base = ARIZONA_WAKE_CONTROL` and `wake_invert = 1`, integrating low-power wake events with regmap IRQ handling.

## Risks
- `wm8998_patch()` applies its patch unconditionally; if used for a later revision that does not need it, correctness depends on the broader core selecting this function only where appropriate.
- Unlike the WM8997 file, the IRQ chip objects are non-const globals, so accidental mutation by other code would affect interrupt handling.
- Readable and volatile predicates are long whitelists; omissions or wrong variant assumptions can break feature access or cache dynamic status.
- AOD wake inversion is part of the IRQ-chip data and must match the hardware wake-control polarity.

## Test/Build Signals
- Build signals include successful link of `wm8998_patch`, `wm8998_aod`, `wm8998_irq`, and `wm8998_i2c_regmap`.
- Probe should create the big-endian 32-bit/16-bit regmap and register the patch table.
- Runtime checks should cover AOD wake IRQs, main IRQ status/mask/ack behavior, ASRC status, AIF3/SPDIF register access, and cache synchronization across PM transitions.
