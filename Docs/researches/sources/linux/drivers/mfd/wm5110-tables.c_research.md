# Research: sources/linux/drivers/mfd/wm5110-tables.c

## Purpose
This file supplies the static WM5110 data used by the Arizona MFD core: revision-specific register patches, regmap IRQ chip descriptors, register defaults, and register access policy callbacks. It does not probe hardware itself; bus/core code imports these exported tables to make a WM5110 register map cacheable and to route WM5110 interrupt bits through regmap-irq.

## Important APIs/data structures
The exported API surface is `wm5110_patch()`, `wm5110_aod`, `wm5110_irq`, `wm5110_revd_irq`, `wm5110_spi_regmap`, and `wm5110_i2c_regmap`. The revision patch arrays are `struct reg_sequence` tables selected by `arizona->rev`. The IRQ descriptions are `struct regmap_irq` arrays behind `struct regmap_irq_chip` instances: the always-on-domain chip has one status register, the normal pre-D IRQ chip has five status registers, and the Rev-D IRQ chip has six status registers for newer V2 and speaker/headphone fault bits. `wm5110_reg_default[]` seeds the regcache. `wm5110_readable_register()` and `wm5110_volatile_register()` define which 32-bit register addresses regmap may access or cache, with helper predicates for revision-dependent ADSP memory windows.

## Control flow
Core WM5110 initialization calls `wm5110_patch()`, which registers the Rev-A, Rev-B, Rev-D, or default Rev-E-and-later patch table with the chip regmap. Later regmap users call the readable and volatile callbacks whenever they validate access or decide whether cached values are usable. The callbacks use large switch tables for ordinary Arizona control/status registers and delegate high address ranges to `wm5110_is_adsp_memory()`, which chooses Rev-B or Rev-D ADSP memory geometry by inspecting `arizona->rev`. IRQ setup elsewhere passes one of the exported `regmap_irq_chip` structures into regmap-irq; this file only supplies the register offsets, masks, ack bases, mask bases, wake base for AOD IRQs, and array sizes.

## Dependencies
The implementation depends on `linux/mfd/arizona/core.h`, `linux/mfd/arizona/registers.h`, local `arizona.h`, regmap, regmap-irq, and the Arizona device state exposed by `struct arizona`. It assumes the register and IRQ constants from the Arizona headers are synchronized with the silicon revision tables here. It also depends on regmap cache semantics for `REGCACHE_MAPLE`, big-endian register/value formatting, and `regmap_register_patch()`.

## Integration points
The exported regmap configs are consumed by WM5110 I2C/SPI front ends or Arizona core setup. The IRQ chip descriptors integrate with the Arizona MFD interrupt controller. `wm5110_patch()` integrates with chip bring-up before child codec/DSP drivers depend on corrected defaults. The ADSP readable/volatile ranges are integration points for firmware loaders and DSP runtime code because they permit high address memory windows while keeping unrelated addresses inaccessible to regmap.

## Risks
The primary risk is table drift: a wrong register default, patch value, IRQ mask, or ADSP memory range can silently corrupt hardware setup or make a child driver unable to access a required register. Revision selection is coarse: Rev-D gets its own patch and IRQ layout, while all other revisions beyond the explicitly listed cases use the Rev-E patch path. The access callbacks are long allowlists, so newly introduced registers must be added deliberately or regmap reads can fail. Volatile/cache mistakes are especially risky for IRQ/status/DSP buffer registers because stale cached values can hide hardware state changes.

## Test/build signals
Compile coverage comes from enabling the Arizona/WM5110 MFD configuration that builds this table object with the bus/core users that reference its exports. Useful runtime signals are successful `regmap_register_patch()` during WM5110 probe, regmap-irq registration using the expected normal or Rev-D chip, readable accesses to codec/DSP windows, and absence of regmap access-denied warnings for valid child-driver registers. There are no local self-tests in this file; validation is mostly kernel build plus hardware probe, IRQ, codec, and DSP smoke testing.
