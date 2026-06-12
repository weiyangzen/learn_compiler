# Research: sources/linux/drivers/mfd/wm5102-tables.c

## Purpose
This file supplies WM5102-specific data tables and regmap metadata for the Arizona MFD core. It contains revision-specific register patches, normal and always-on-domain IRQ descriptions, default register values, readable/volatile register callbacks, and exported SPI/I2C regmap configurations.

## Important APIs/Data Structures
- `wm5102_reva_patch[]` and `wm5102_revb_patch[]` are revision-specific `struct reg_sequence` arrays.
- `wm5102_patch()` selects a patch based on `arizona->rev` and applies it with `regmap_multi_reg_write_bypassed()`.
- `wm5102_aod_irqs[]` and exported `wm5102_aod` describe always-on-domain wake-capable IRQs.
- `wm5102_irqs[]` and exported `wm5102_irq` describe the main five-register Arizona IRQ block.
- `wm5102_reg_default[]` is the large regcache default table for core, audio, mixer, DSP, EQ, DRC, ASRC/ISRC, and related registers.
- `wm5102_readable_register()` and `wm5102_volatile_register()` whitelist registers and memory windows for regmap access/cache behavior.
- Exported `wm5102_spi_regmap` and `wm5102_i2c_regmap` configure 32-bit big-endian register addresses and 16-bit big-endian values.

## Control Flow
There is no probe function in this file. The Arizona bus-specific/core code imports these exported symbols during WM5102 device initialization. The core applies `wm5102_patch()` after revision detection, registers the IRQ chips using the table metadata, and initializes regmap with either the SPI or I2C configuration depending on bus. Regmap then uses the readable/volatile callbacks to accept or reject register operations and to decide which registers are cached.

## Dependencies
- Arizona core and register headers for register addresses, IRQ IDs, masks, and `struct arizona`.
- Linux regmap, regmap-irq, device, and module export infrastructure.
- The main Arizona MFD driver that consumes the exported patch, IRQ, and regmap symbols.

## Integration Points
- SPI and I2C bus glue use the exported regmap configs for WM5102 devices.
- The Arizona interrupt core consumes `wm5102_irq` and `wm5102_aod` to expose main and wake-capable interrupt domains.
- The codec/DSP/audio child drivers rely on the defaults and access callbacks to keep regcache coherent across power states and large DSP memory windows.

## Risks
- Most of the file is declarative register data; errors in defaults, masks, or readable/volatile classification can cause subtle runtime failures without compiler diagnostics.
- `wm5102_patch()` treats all nonzero revisions as Rev B patch users, so later revisions must remain compatible or update this selection logic.
- Large address-window checks in readable/volatile callbacks must stay aligned with hardware memory maps; overly broad ranges could permit invalid access, while narrow ranges could block DSP firmware/control paths.
- The SPI config has `pad_bits = 16` while I2C does not; bus glue must choose the correct config.

## Test/Build Signals
- Build requires Arizona MFD register definitions and regmap support.
- Compile/link signals include successful export of `wm5102_spi_regmap`, `wm5102_i2c_regmap`, `wm5102_irq`, `wm5102_aod`, and `wm5102_patch()`.
- Runtime validation should include regcache sync, revision patch application, main IRQ and AOD IRQ delivery/wake, readable-register rejection of invalid addresses, volatile status behavior, and DSP memory-window access.
