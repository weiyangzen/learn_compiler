# Research: sources/linux/drivers/mfd/cs47l85-tables.c

## Purpose
This file provides CS47L85-specific register data for the Madera MFD stack. It describes revision-specific patch sequences, 16-bit register defaults, readable and volatile register ranges, ADSP memory windows, and exported SPI/I2C regmap configurations for both the normal 16-bit codec map and the 32-bit DSP/write-sequencer map.

## Important APIs/Data Structures
`cs47l85_patch(struct madera *madera)` is the exported patch entry point. It chooses one 16-bit and one 32-bit `struct reg_sequence` array based on `madera->rev`, applies the 16-bit patch to `madera->regmap`, then applies the 32-bit patch to `madera->regmap_32bit`.

The patch tables are split by revision and width: `cs47l85_reva_16_patch[]`, `cs47l85_revc_16_patch[]`, `cs47l85_reva_32_patch[]`, and `cs47l85_revc_32_patch[]`. Revisions `0` and `1` use the larger Rev A patch sets; all later revisions use the Rev C tables.

`cs47l85_reg_default[]` is the 16-bit default register cache table. It covers a larger feature set than CS47L35, including more FLLs, inputs, outputs, AIFs, SLIMbus rates, GPIOs, DSP routes, ASRC/ISRC blocks, ANC/FCL/FCR controls, and IRQ masks.

`cs47l85_is_adsp_memory()` defines the 32-bit ADSP memory ranges. `cs47l85_16bit_readable_register()` and `cs47l85_16bit_volatile_register()` classify the normal register map. `cs47l85_32bit_readable_register()` and `cs47l85_32bit_volatile_register()` allow write-sequencer entries, OTP headphone-detect calibration registers, DSP1 through DSP7 control windows, and the ADSP memory ranges.

The exported regmap configs are `cs47l85_16bit_spi_regmap`, `cs47l85_16bit_i2c_regmap`, `cs47l85_32bit_spi_regmap`, and `cs47l85_32bit_i2c_regmap`. They use 32-bit register addresses, big-endian formatting, maple caching, SPI pad bits where required, and `reg_stride = 2` for 32-bit register access.

## Control Flow
Bus setup code instantiates regmaps from the exported config objects, then Madera core calls `cs47l85_patch()` for CS47L85 devices. The patch function switches on `madera->rev`, computes the selected patch pointers and lengths, applies the 16-bit patch first, returns immediately on failure, then applies the 32-bit patch and returns its failure if any. Success returns zero.

Regmap later drives the static predicate callbacks. The 16-bit readable switch enumerates normal hardware blocks and status registers; the 16-bit volatile switch narrows that to reset/revision, status, detection, output, ASRC, clock-control, and IRQ raw/status registers. The 32-bit readable and volatile callbacks are intentionally identical in shape, marking sequencer, OTP, DSP1-DSP7 control/scratch, and ADSP memory as live 32-bit regions.

## Dependencies
This file depends on Linux regmap and device logging, Madera core state, exported symbol support, and register definitions from `<linux/mfd/madera/core.h>`, `<linux/mfd/madera/registers.h>`, and local `madera.h`. It relies on `madera->rev`, `madera->regmap`, and `madera->regmap_32bit` being initialized before patching.

## Integration Points
`madera-spi.c` and `madera-i2c.c` select these regmap configs for CS47L85 transport setup. `madera-core.c` selects `cs47l85_patch()` for the CS47L85 type before child MFD drivers rely on the codec. The tables gate access for downstream audio, DSP, GPIO, IRQ, pinctrl, extcon, and clock-related users through the shared regmap instances.

Revision-dependent patching is a key integration point with silicon identification. A wrong `madera->rev` value would select the wrong patch sequence, including the large Rev A 32-bit program or the smaller Rev C update.

## Risks
The main risk is metadata drift from the hardware specification. Missing readable entries can make valid child-driver accesses fail, missing volatile entries can return stale cache for changing status registers, and wrong defaults can corrupt cache synchronization assumptions. The wide ADSP memory ranges and DSP1-DSP7 register ranges are high impact because they affect firmware, coefficient, and scratch access.

Patch ordering also matters. The file applies the 16-bit patch before the 32-bit patch and aborts on first failure; callers should treat a partial patch failure as a device initialization failure. Future silicon revisions need explicit review because the default branch currently treats every revision other than `0` or `1` as Rev C-compatible.

## Test/Build Signals
Build signals include successful resolution of all Madera and CS47L85 register constants, exported configs matching declarations in `drivers/mfd/madera.h`, and successful linkage with Madera SPI, I2C, and core drivers. Runtime signals include successful creation of both regmaps, correct revision-specific patch selection, both patch registrations returning zero, no regmap denial for expected child-driver register accesses, volatile status paths reflecting hardware changes, and 32-bit DSP/write-sequencer operations respecting the stride and endianness settings.
